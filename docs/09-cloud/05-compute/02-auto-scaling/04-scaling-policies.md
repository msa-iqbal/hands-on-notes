# Scaling Policies

Scaling policies define how cloud infrastructure automatically increases or decreases its computing capacity in response to workload demand, schedules, or operational conditions.

They are a fundamental part of cloud auto scaling because they determine when scaling should happen, how much capacity should change, and which conditions should trigger the operation.

For example, an application may normally run with two virtual machines. When CPU utilization remains above 70% for several minutes, a scaling policy can add two more instances. When demand decreases, another policy can remove unnecessary instances.

Scaling policies help organizations maintain application performance while controlling infrastructure costs.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Explain scaling policies and their purpose.
* Understand target tracking policies.
* Understand step scaling and simple scaling.
* Explain scheduled and predictive scaling.
* Understand metric-based scaling.
* Configure scale-out and scale-in behavior.
* Understand cooldown and stabilization periods.
* Compare scaling policy strategies.
* Implement basic cloud scaling policies.
* Apply scaling policy best practices.

# 🗁 What Is a Scaling Policy?

A scaling policy is a set of rules that controls how an auto scaling system changes the capacity of a workload.

A policy typically defines:

* The metric or event used to evaluate demand.
* The threshold or target condition.
* The scaling action.
* The number of instances to add or remove.
* Minimum and maximum capacity.
* Evaluation periods.
* Cooldown or stabilization behavior.

For example:

```text
Metric: Average CPU utilization
Target: 60%
Minimum instances: 2
Maximum instances: 10

When CPU utilization increases:
    Add instances when required.

When CPU utilization decreases:
    Remove unnecessary instances.
```

The actual behavior depends on the scaling policy type and the cloud platform.

# 🗁 Scaling Policy Architecture

A typical policy-based auto scaling system contains several components.

```mermaid
flowchart TD
    A["Application Workload"] --> B["Monitoring and Metrics"]
    B --> C["Scaling Policy Evaluation"]
    C --> D{"Scaling Condition Met?"}
    D -->|Yes| E["Scaling Action"]
    D -->|No| F["Continue Monitoring"]
    E --> G["Auto Scaling Group"]
    G --> H["Add or Remove Instances"]
    H --> I["Updated Application Capacity"]
    I --> B
```

**Application Workload:** Generates traffic and resource consumption.

**Monitoring and Metrics:** Collects CPU, memory, request count, queue depth, and other measurements.

**Scaling Policy Evaluation:** Determines whether the configured conditions are satisfied.

**Scaling Action:** Requests an increase or decrease in capacity.

**Auto Scaling Group:** Manages the number of running instances within configured limits.

# 🗁 Types of Scaling Policies

Common scaling policy strategies include:

| Policy Type | Description |
|---|---|
| Target tracking | Maintains a metric near a configured target |
| Step scaling | Changes capacity according to threshold ranges |
| Simple scaling | Applies a fixed scaling action after a threshold is reached |
| Scheduled scaling | Changes capacity at predetermined times |
| Predictive scaling | Uses forecasts to prepare capacity for expected demand |
| Dynamic scaling | Adjusts capacity in response to changing workload conditions |
| Reactive scaling | Responds after demand or resource utilization changes |

Some categories overlap. For example, target tracking and step scaling are forms of dynamic scaling, while reactive scaling describes when the system responds.

# 🗁 Target Tracking Scaling

Target tracking scaling attempts to maintain a selected metric near a configured target value.

The auto scaling system continuously evaluates the metric and adjusts capacity as necessary.

For example:

```text
Target CPU utilization: 60%

Current CPU utilization: 85%
Action: Increase capacity.

Current CPU utilization: 35%
Action: Reduce capacity when safe.
```

The objective is to keep the monitored metric close to the desired target.

Common target metrics include:

* Average CPU utilization.
* Average network utilization.
* Requests per instance.
* Application-specific utilization metrics.
* Queue utilization or backlog per worker.

**Example Architecture**

```mermaid
flowchart TD
    A["Monitor Average CPU"] --> B{"CPU vs Target 60%"}
    B -->|Above Target| C["Scale Out"]
    B -->|Below Target| D["Consider Scale In"]
    B -->|Near Target| E["Maintain Capacity"]
    C --> F["More Instances"]
    D --> G["Fewer Instances"]
    F --> A
    G --> A
    E --> A
```

Target tracking is useful when a workload has a meaningful metric that correlates with required capacity.

However, it is not suitable for every metric. A metric should respond predictably to changes in capacity.

# 🗁 Step Scaling

Step scaling adjusts capacity according to the severity of a metric threshold breach.

Instead of performing the same scaling action for every breach, the policy defines multiple ranges.

Example:

| Average CPU Utilization | Scaling Action |
|---|---|
| Below 40% | No scale-out |
| 60%–69% | Add 1 instance |
| 70%–84% | Add 2 instances |
| 85% or higher | Add 3 instances |

This approach allows the scaling system to respond more aggressively when demand increases significantly.

**Example Flow**

```mermaid
flowchart TD
    A["Evaluate CPU Utilization"] --> B{"CPU Level"}
    B -->|60%-69%| C["Add 1 Instance"]
    B -->|70%-84%| D["Add 2 Instances"]
    B -->|85% or Higher| E["Add 3 Instances"]
    B -->|Below 60%| F["No Scale-Out"]
    C --> G["Updated Capacity"]
    D --> G
    E --> G
    F --> G
```

Step scaling is useful when different levels of resource pressure require different capacity adjustments.

# 🗁 Simple Scaling

Simple scaling performs a fixed scaling action when a configured alarm or threshold condition is triggered.

For example:

```text
Condition:
Average CPU utilization exceeds 75%.

Action:
Add 2 instances.
```

After the scaling action, the system may wait for a cooldown period before allowing another simple scaling operation.

Simple scaling is straightforward, but it provides less flexibility than target tracking or step scaling.

It is useful for basic scaling scenarios where predictable, fixed actions are sufficient.

# 🗁 Scheduled Scaling

Scheduled scaling changes infrastructure capacity according to a predefined timetable.

It is useful when workload demand follows predictable patterns.

Examples include:

* Business applications used during office hours.
* E-commerce applications with scheduled promotions.
* Batch-processing systems that run overnight.
* Educational platforms with predictable class schedules.
* Applications with known weekly traffic patterns.

Example schedule:

| Time | Desired Instances |
|---|---:|
| 06:00 | 2 |
| 08:00 | 5 |
| 12:00 | 8 |
| 18:00 | 4 |
| 23:00 | 2 |

Scheduled scaling prepares infrastructure before expected demand arrives.

```mermaid
flowchart TD
    A["Scheduled Time"] --> B["Evaluate Schedule"]
    B --> C["Update Desired Capacity"]
    C --> D["Auto Scaling System"]
    D --> E["Launch or Remove Instances"]
    E --> F["Capacity Matches Schedule"]
```

Scheduled scaling is especially effective when traffic patterns are predictable.

# 🗁 Predictive Scaling

Predictive scaling uses historical workload data and forecasting techniques to estimate future resource requirements.

Instead of waiting for demand to increase, the system can prepare capacity before expected demand arrives.

For example, historical data may show that traffic increases every weekday morning.

A predictive scaling system can forecast the increase and prepare additional instances in advance.

```mermaid
flowchart TD
    A["Historical Metrics"] --> B["Demand Forecasting"]
    B --> C["Predicted Future Workload"]
    C --> D["Capacity Planning"]
    D --> E["Schedule Capacity Increase"]
    E --> F["Additional Instances Ready"]
    F --> G["Expected Demand Arrives"]
```

Predictive scaling is useful for:

* Daily traffic patterns.
* Weekly business cycles.
* Seasonal workloads.
* Known recurring usage spikes.

Predictions are not guarantees. Unexpected traffic, new application behavior, and external events can make forecasts inaccurate.

Predictive scaling should normally be combined with reactive scaling to handle demand that differs from the forecast.

# 🗁 Reactive Scaling

Reactive scaling changes capacity after monitoring detects a workload condition that requires more or fewer resources.

For example:

```text
CPU utilization exceeds 80%.
    ↓
Monitoring detects the condition.
    ↓
Scaling policy evaluates the metric.
    ↓
Auto scaling launches additional instances.
```

Reactive scaling is useful for unpredictable workloads.

However, it has a response delay.

The application may experience increased latency while new instances are being provisioned and initialized.

# 🗁 Scaling Metrics

Scaling policies depend on metrics that represent workload demand or resource pressure.

Common metrics include:

| Metric | Scaling Purpose |
|---|---|
| CPU utilization | Detect processing pressure |
| Memory utilization | Detect memory pressure |
| Request count | Measure application traffic |
| Requests per instance | Measure load per application server |
| Network throughput | Detect network saturation |
| Queue depth | Measure pending background work |
| Queue age | Measure how long tasks remain unprocessed |
| Active connections | Measure concurrent application connections |
| Response latency | Identify performance degradation |
| Custom business metrics | Represent application-specific demand |

The selected metric should have a clear relationship with required capacity.

For example, CPU utilization is useful for compute-intensive applications, while queue depth may be more meaningful for asynchronous workers.

# 🗁 Metric Thresholds

A threshold is a configured metric value that influences scaling decisions.

Example:

```text
Scale-Out Threshold: 75%
Scale-In Threshold: 35%
```

The difference between scale-out and scale-in thresholds helps prevent unnecessary capacity changes around a single boundary.

Without proper thresholds, an application may repeatedly increase and decrease capacity.

This behavior is known as scaling oscillation or thrashing.

**Example**

```mermaid
flowchart TD
    A["Monitor CPU"] --> B{"CPU >= 75%?"}
    B -->|Yes| C["Scale Out"]
    B -->|No| D{"CPU <= 35%?"}
    D -->|Yes| E["Consider Scale In"]
    D -->|No| F["Maintain Capacity"]
    C --> G["Continue Monitoring"]
    E --> G
    F --> G
    G --> A
```

Thresholds should be selected according to application behavior, startup time, performance requirements, and expected traffic.

# 🗁 Scale-Out Policies

Scale-out policies increase available capacity.

A scale-out action may:

* Add more VM instances.
* Increase container replicas.
* Add background workers.
* Increase a managed instance group's size.
* Increase the capacity of a supported managed service.

Example:

```text
Current Capacity: 3 instances
Scale-Out Action: Add 2 instances
New Capacity: 5 instances
```

Scale-out policies should consider:

* Maximum capacity.
* Instance startup time.
* Load balancer registration.
* Application initialization.
* Database connection limits.
* Shared storage capacity.
* Dependency service limits.

Adding more application servers does not automatically increase the capacity of every dependency.

# 🗁 Scale-In Policies

Scale-in policies reduce available capacity when demand decreases.

Example:

```text
Current Capacity: 8 instances
Scale-In Action: Remove 2 instances
New Capacity: 6 instances
```

Scale-in operations should protect active requests and important application state.

Common considerations include:

* Graceful shutdown.
* Connection draining.
* Worker task completion.
* Load balancer deregistration.
* Minimum capacity.
* Instance termination protection.
* Stateful data handling.

A scale-in policy should avoid terminating an instance while it is performing critical work.

# 🗁 Minimum and Maximum Capacity

Scaling policies operate within configured capacity boundaries.

**Minimum Capacity**

The smallest number of instances that the scaling system should maintain.

**Maximum Capacity**

The largest number of instances that the scaling system is allowed to provision.

**Desired Capacity**

The target number of instances that the scaling system attempts to maintain.

Example:

```text
Minimum Capacity: 2
Desired Capacity: 4
Maximum Capacity: 10
```

The scaling system can adjust the desired capacity between two and ten instances.

```mermaid
flowchart TD
    A["Minimum: 2"] --> B["Allowed Capacity Range"]
    B --> C["Desired: 4"]
    B --> D["Maximum: 10"]
    C --> E["Scaling Actions"]
    E --> F["Maintain Between 2 and 10"]
```

These limits protect against both insufficient capacity and uncontrolled infrastructure growth.

# 🗁 Cooldown Periods

A cooldown period is a waiting interval after a scaling action during which additional scaling decisions may be delayed or controlled.

Its purpose is to prevent rapid, repeated scaling actions while the system is still adjusting.

For example:

```text
Scale-Out Action:
Add 2 instances.

Cooldown:
180 seconds.
```

During this period, the scaling system can avoid reacting to temporary metric fluctuations.

Cooldown behavior differs across cloud providers and scaling policy types.

Some systems use cooldowns, while others use instance warmup periods, stabilization windows, or metric evaluation controls.

# 🗁 Instance Warmup

Instance warmup is the time required for a newly launched instance to become ready to handle normal workload.

An instance may need to:

* Boot the operating system.
* Install or initialize application components.
* Load configuration.
* Connect to databases.
* Populate caches.
* Register with a load balancer.
* Pass health checks.

For example:

```text
Instance Launch: 10:00:00
Application Initialization: 10:00:30
Health Check Passed: 10:01:00
Ready for Traffic: 10:01:00
```

Scaling policies should account for warmup time so that newly launched instances are not treated as fully operational too early.

# 🗁 Stabilization Windows

A stabilization window helps prevent unnecessary scaling changes when metrics fluctuate.

For example, CPU utilization may briefly rise because of a temporary background task.

Immediately scaling out and then scaling back in can create unnecessary infrastructure changes.

A stabilization strategy considers recent metric behavior before applying a scaling action.

This is particularly important for workloads with:

* Sudden short-lived traffic spikes.
* Bursty background jobs.
* Irregular request patterns.
* Slow application initialization.
* Delayed monitoring metrics.

# 🗁 Scaling Policies in AWS

AWS EC2 Auto Scaling supports several scaling policy types.

Common options include:

* Target tracking scaling.
* Step scaling.
* Simple scaling.
* Scheduled scaling.
* Predictive scaling.

**Create a target tracking policy**

The following example creates a target tracking policy for an existing Auto Scaling group.

```bash
aws autoscaling put-scaling-policy \
  --auto-scaling-group-name my-auto-scaling-group \
  --policy-name cpu-target-tracking \
  --policy-type TargetTrackingScaling \
  --target-tracking-configuration '{
    "PredefinedMetricSpecification": {
      "PredefinedMetricType": "ASGAverageCPUUtilization"
    },
    "TargetValue": 60.0
  }'
```

This policy attempts to maintain average CPU utilization near 60%.

**Inspect scaling policies**

```bash
aws autoscaling describe-policies \
  --auto-scaling-group-name my-auto-scaling-group
```

**Configure capacity limits**

```bash
aws autoscaling update-auto-scaling-group \
  --auto-scaling-group-name my-auto-scaling-group \
  --min-size 2 \
  --max-size 10 \
  --desired-capacity 4
```

The Auto Scaling group and its launch configuration or launch template must already exist.

# 🗁 Scaling Policies in Azure

Azure Virtual Machine Scale Sets support autoscale configurations using metrics, schedules, and capacity limits.

An autoscale configuration can define:

* Minimum instance count.
* Maximum instance count.
* Default capacity.
* Metric-based rules.
* Scale-out actions.
* Scale-in actions.
* Scheduled capacity changes.

**Inspect a VM Scale Set**

```bash
az vmss show \
  --resource-group my-resource-group \
  --name my-vmss
```

**Inspect autoscale settings**

```bash
az monitor autoscale list \
  --resource-group my-resource-group
```

**Create an autoscale setting**

A representative Azure CLI workflow is:

```bash
az monitor autoscale create \
  --resource-group my-resource-group \
  --resource my-vmss \
  --resource-type Microsoft.Compute/virtualMachineScaleSets \
  --name vmss-autoscale \
  --min-count 2 \
  --max-count 10 \
  --count 2
```

Metric-based rules can then be added to the autoscale setting.

The metric resource, aggregation, threshold, time grain, evaluation window, and scaling action must be configured according to the workload and Azure Monitor metric definitions.

# 🗁 Scaling Policies in Google Cloud

Google Cloud Managed Instance Groups support autoscaling based on supported utilization metrics, schedules, and other configuration options.

A managed instance group can automatically adjust its size according to configured policies.

**Create a managed instance group**

An existing instance template is required.

```bash
gcloud compute instance-groups managed create web-mig \
  --template=web-template \
  --size=2 \
  --zone=us-central1-a
```

**Configure CPU-based autoscaling**

```bash
gcloud compute instance-groups managed set-autoscaling web-mig \
  --zone=us-central1-a \
  --max-num-replicas=10 \
  --min-num-replicas=2 \
  --target-cpu-utilization=0.60 \
  --cool-down-period=120
```

**Inspect the managed instance group**

```bash
gcloud compute instance-groups managed describe web-mig \
  --zone=us-central1-a
```

This example configures CPU-based autoscaling with a target utilization of 60%.

The managed instance group must have a valid instance template, and the selected zone must support the required resources.

# 🗁 Choosing the Right Scaling Policy

Different workloads require different scaling strategies.

| Workload | Recommended Strategy |
|---|---|
| Stable web application | Target tracking |
| CPU-intensive service | CPU-based target tracking |
| Queue-based workers | Queue-depth-based scaling |
| Predictable business traffic | Scheduled scaling |
| Seasonal e-commerce traffic | Predictive plus reactive scaling |
| Bursty background jobs | Step scaling or event-driven scaling |
| Simple low-complexity workload | Simple scaling |
| Latency-sensitive application | Predictive and reactive scaling together |

The best policy depends on workload characteristics rather than the cloud provider alone.

# 🗁 Combining Multiple Scaling Policies

A production application may use multiple scaling strategies together.

For example:

* Scheduled scaling increases capacity before office hours.
* Target tracking maintains average CPU utilization.
* Reactive scaling responds to unexpected traffic.
* Scale-in policies reduce excess capacity during quiet periods.

```mermaid
flowchart TD
    A["Application Capacity"] --> B["Scheduled Policy"]
    A --> C["Target Tracking Policy"]
    A --> D["Reactive Policy"]
    B --> E["Scaling Decision"]
    C --> E
    D --> E
    E --> F["Minimum and Maximum Limits"]
    F --> G["Scale Out or Scale In"]
    G --> H["Updated Capacity"]
    H --> A
```

Multiple policies must be configured carefully to avoid conflicting scaling decisions.

# 🗁 Scaling Policy Problems

| Problem | Possible Cause | Troubleshooting |
|---|---|---|
| Instances scale out too frequently | Threshold too sensitive | Review metric thresholds and evaluation periods |
| Instances scale in too quickly | Insufficient stabilization | Increase scale-in protection or stabilization |
| CPU remains high after scale-out | Application bottleneck or insufficient capacity | Review application profiling and dependency limits |
| Too many instances are launched | Maximum capacity too high or policy too aggressive | Review capacity boundaries |
| Instances are removed during active work | Missing graceful shutdown or connection draining | Configure termination handling |
| Scaling does not happen | Metric unavailable or policy condition not met | Inspect monitoring and scaling activity logs |
| Scheduled scaling occurs at the wrong time | Time zone or schedule configuration issue | Verify schedule and time zone |
| New instances receive traffic too early | Warmup or health checks are incomplete | Review readiness and load balancer health checks |
| Infrastructure costs increase unexpectedly | Poor thresholds or overprovisioning | Analyze scaling history and utilization |
| Scaling repeatedly reverses direction | Oscillation around thresholds | Introduce separate scale-in and scale-out conditions |

# 🗁 Scaling Policy Best Practices

* Choose metrics that accurately represent workload demand.
* Set realistic minimum and maximum capacity.
* Use target tracking when a suitable utilization metric exists.
* Use step scaling when different threshold levels require different actions.
* Use scheduled scaling for predictable workload patterns.
* Combine predictive scaling with reactive scaling when appropriate.
* Configure suitable instance warmup periods.
* Avoid scaling on short-lived metric fluctuations.
* Use different scale-out and scale-in thresholds where appropriate.
* Protect active requests during scale-in.
* Verify new instances pass health checks before receiving traffic.
* Monitor scaling activities and application performance.
* Review scaling policy effectiveness regularly.
* Account for database and dependency capacity.
* Test scaling policies under realistic load.
* Maintain cost controls and resource quotas.
* Document policy settings and expected behavior.

# 🗁 Practical Lab: Configure an AWS Target Tracking Policy

This lab demonstrates how to configure a target tracking scaling policy for an existing EC2 Auto Scaling group.

**Requirements**

* An AWS account.
* AWS CLI installed and authenticated.
* An existing EC2 launch template.
* An existing Auto Scaling group.
* Permission to manage EC2 Auto Scaling resources.

**Step 1: Inspect the Auto Scaling group**

```bash
aws autoscaling describe-auto-scaling-groups \
  --auto-scaling-group-names my-auto-scaling-group
```

**Step 2: Review its current capacity**

```bash
aws autoscaling describe-auto-scaling-groups \
  --auto-scaling-group-names my-auto-scaling-group \
  --query "AutoScalingGroups[].{Min:MinSize,Max:MaxSize,Desired:DesiredCapacity}"
```

**Step 3: Set capacity boundaries**

```bash
aws autoscaling update-auto-scaling-group \
  --auto-scaling-group-name my-auto-scaling-group \
  --min-size 2 \
  --max-size 8 \
  --desired-capacity 2
```

**Step 4: Create a target tracking policy**

```bash
aws autoscaling put-scaling-policy \
  --auto-scaling-group-name my-auto-scaling-group \
  --policy-name lab-cpu-target-tracking \
  --policy-type TargetTrackingScaling \
  --target-tracking-configuration '{
    "PredefinedMetricSpecification": {
      "PredefinedMetricType": "ASGAverageCPUUtilization"
    },
    "TargetValue": 60.0
  }'
```

**Step 5: Inspect the scaling policy**

```bash
aws autoscaling describe-policies \
  --auto-scaling-group-name my-auto-scaling-group
```

**Step 6: Inspect scaling activities**

```bash
aws autoscaling describe-scaling-activities \
  --auto-scaling-group-name my-auto-scaling-group \
  --max-records 10
```

**Step 7: Monitor the workload**

Use Amazon CloudWatch to observe:

* Average CPU utilization.
* Number of running instances.
* Desired capacity.
* Scaling activities.
* Application response time.

**Step 8: Generate controlled test workload**

For a Linux test instance, a temporary CPU workload can be generated using `stress-ng`, if installed:

```bash
stress-ng --cpu 2 --timeout 300s
```

Observe whether the Auto Scaling group increases its capacity when the policy's conditions are satisfied.

The scaling response depends on metric publication, evaluation periods, instance warmup, and available capacity.

**Step 9: Stop the test workload**

Wait for the workload to finish or stop it manually.

Observe whether the scaling system reduces excess capacity according to its scale-in behavior.

**Step 10: Review the results**

Confirm that:

* The scaling policy exists.
* Capacity remains within configured boundaries.
* Scaling activities are recorded.
* New instances become healthy.
* Scale-in behavior respects the configured limits.

**Lab Outcome**

You have configured a target tracking policy, established capacity boundaries, inspected scaling activities, and observed how workload metrics influence infrastructure capacity.

# 🗁 Knowledge Check

1. What is a scaling policy?
2. What information does a scaling policy define?
3. How does target tracking scaling work?
4. What is the difference between target tracking and step scaling?
5. What is simple scaling?
6. When should scheduled scaling be used?
7. How does predictive scaling differ from reactive scaling?
8. What is the purpose of a scaling metric?
9. Why might queue depth be more useful than CPU utilization for background workers?
10. What is a scaling threshold?
11. Why should scale-out and scale-in thresholds sometimes differ?
12. What is scaling oscillation?
13. What is the difference between minimum, maximum, and desired capacity?
14. What is a cooldown period?
15. What is instance warmup?
16. Why should new instances pass health checks before receiving traffic?
17. What is graceful termination?
18. Why is scale-in more complicated for stateful workloads?
19. How can multiple scaling policies be combined?
20. Which AWS scaling policy attempts to maintain a target metric?
21. Which Google Cloud service supports CPU-based managed instance group autoscaling?
22. What should administrators inspect when scaling does not occur?
23. Why should scaling policies be tested under realistic workload conditions?
24. How can scaling policies help optimize cloud expenditure?

# 🗁 Official Documentation

* [AWS EC2 Auto Scaling Policies](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-scale-based-on-demand.html)
* [AWS Target Tracking Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-scaling-target-tracking.html)
* [AWS Step Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-scaling-simple-step.html)
* [AWS Scheduled Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-scheduled-scaling.html)
* [AWS Predictive Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-predictive-scaling.html)
* [Azure Autoscale Overview](https://learn.microsoft.com/azure/azure-monitor/autoscale/autoscale-overview)
* [Azure Autoscale Best Practices](https://learn.microsoft.com/azure/azure-monitor/autoscale/autoscale-best-practices)
* [Google Cloud MIG Autoscaling](https://cloud.google.com/compute/docs/autoscaler)
* [Google Cloud Autoscaling Concepts](https://cloud.google.com/compute/docs/autoscaler/scaling-cloud-monitoring-metrics)
