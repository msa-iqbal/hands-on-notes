# VM Scaling Troubleshooting

VM scaling troubleshooting focuses on diagnosing problems that prevent cloud virtual machines from increasing or decreasing compute capacity as expected.

Cloud environments support different scaling mechanisms, including manual resizing, automated scaling, scheduled scaling, and policy-based scaling.

Scaling failures can result in insufficient capacity, incorrect policies, quota restrictions, unhealthy instances, resource bottlenecks, or application-level limitations.

Effective troubleshooting requires examining both the cloud scaling configuration and the workload running inside the VM.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Understand VM scaling mechanisms.
* Diagnose failed vertical scaling operations.
* Investigate horizontal autoscaling problems.
* Identify scaling policy configuration errors.
* Troubleshoot instance health and replacement failures.
* Diagnose CPU, memory, and application bottlenecks.
* Investigate cloud quotas and capacity restrictions.
* Configure effective scaling metrics and thresholds.
* Validate scaling behavior through load testing.
* Apply scaling reliability and cost-optimization practices.

# 🗁 VM Scaling Fundamentals

### 🖆 What Is VM Scaling?

VM scaling adjusts computing resources to match workload requirements.

The two primary approaches are:

**Vertical scaling**

Increasing or decreasing the resources assigned to an existing VM.

Examples:

* Increasing vCPU count.
* Increasing memory.
* Changing instance family.
* Moving to a larger VM size.

**Horizontal scaling**

Increasing or decreasing the number of VM instances serving a workload.

Examples:

* Adding application instances.
* Removing unnecessary instances.
* Scaling a managed instance group.
* Adjusting an autoscaling group.

### 🖆 Vertical vs Horizontal Scaling

| Characteristic | Vertical Scaling | Horizontal Scaling |
|---|---|---|
| Method | Resize an existing VM | Add or remove VMs |
| Capacity | More resources per VM | More VM instances |
| Availability | May require downtime | Can preserve availability |
| Complexity | Relatively simple | Requires distributed design |
| Application changes | Often minimal | May require stateless design |
| Scaling limit | Hardware and VM size limits | Quotas and platform limits |
| Typical use | Databases and individual workloads | Web and application tiers |

### 🖆 VM Scaling Architecture

```mermaid
flowchart TD
    USERS[Incoming Workload]
    MONITOR[Cloud Monitoring]
    POLICY[Scaling Policy]
    DECISION{Scaling Decision}
    ADD[Add VM Instances]
    REMOVE[Remove VM Instances]
    RESIZE[Resize Existing VM]
    APP[Application Capacity]

    USERS --> MONITOR
    MONITOR --> POLICY
    POLICY --> DECISION
    DECISION -->|Horizontal Up| ADD
    DECISION -->|Horizontal Down| REMOVE
    DECISION -->|Vertical| RESIZE
    ADD --> APP
    REMOVE --> APP
    RESIZE --> APP
```

### 🖆 Common Scaling Problems

| Problem | Possible Cause |
|---|---|
| VM resize fails | Unsupported size or quota |
| Autoscaling does not trigger | Incorrect metric or threshold |
| New VM fails health checks | Application startup failure |
| Instances scale too slowly | Cooldown or provisioning delay |
| Continuous scale-out | Unstable scaling metric |
| Repeated scale-in and scale-out | Insufficient stabilization |
| Capacity does not increase | Regional capacity restriction |
| New instances cannot serve traffic | Load balancer registration failure |
| Application remains slow | Database or downstream bottleneck |
| Scaling cost increases unexpectedly | Poor policies or missing limits |

# 🗁 Vertical Scaling Troubleshooting

### 🖆 VM Resize Failure

Common causes:

* Requested VM size is unavailable.
* Current VM family does not support the requested size.
* Regional quota is insufficient.
* Required hardware is unavailable.
* VM must be stopped before resizing.
* Disk or network configuration is incompatible.
* Provider-specific restrictions apply.

Investigation procedure:

1. Record the current VM size.
2. Identify the requested VM size.
3. Check regional availability.
4. Review compute quotas.
5. Check provider operation logs.
6. Inspect VM resize requirements.
7. Retry using an available supported size.

### 🖆 Check Resource Allocation

Linux commands:

```bash
lscpu
```

```bash
free -h
```

```bash
nproc
```

Windows commands:

```powershell
Get-CimInstance Win32_Processor |
  Select-Object Name, NumberOfCores, NumberOfLogicalProcessors
```

```powershell
Get-CimInstance Win32_OperatingSystem |
  Select-Object TotalVisibleMemorySize, FreePhysicalMemory
```

Compare the guest operating system's visible resources with the VM size configured in the cloud console.

### 🖆 Resize Downtime

Some VM resizing operations require a shutdown or restart.

Before resizing:

* Check application availability requirements.
* Confirm maintenance windows.
* Verify backup status.
* Check attached storage behavior.
* Record current configuration.
* Notify affected users.
* Plan rollback.

After resizing, verify:

* VM power state.
* CPU allocation.
* Memory allocation.
* Network interfaces.
* Attached disks.
* Operating system startup.
* Application health.

### 🖆 Vertical Scaling Troubleshooting Workflow

```mermaid
flowchart TD
    START[Resize Operation Fails]
    SIZE[Validate Requested VM Size]
    QUOTA[Check Regional Quota]
    COMPATIBILITY[Check VM Compatibility]
    STATE[Check VM Power State]
    PROVIDER[Inspect Provider Operation Error]
    RESIZE[Retry Supported Resize]
    VERIFY[Verify New Resources]

    START --> SIZE
    SIZE --> QUOTA
    QUOTA --> COMPATIBILITY
    COMPATIBILITY --> STATE
    STATE --> PROVIDER
    PROVIDER --> RESIZE
    RESIZE --> VERIFY
```

# 🗁 Horizontal Autoscaling Troubleshooting

### 🖆 Autoscaling Fundamentals

Autoscaling automatically adjusts the number of VM instances based on workload demand and configured policies.

Typical scaling signals include:

* CPU utilization.
* Memory utilization.
* Network throughput.
* Request count.
* Request latency.
* Queue depth.
* Custom application metrics.

A typical autoscaling system contains:

* Monitoring service.
* Scaling policy.
* Minimum instance count.
* Maximum instance count.
* Desired capacity.
* Instance template or launch configuration.
* Health checks.
* Load balancer integration.

### 🖆 Autoscaling Architecture

```mermaid
flowchart TD
    REQUESTS[Incoming Requests]
    LB[Load Balancer]
    GROUP[VM Instance Group]
    METRICS[Monitoring Metrics]
    POLICY[Autoscaling Policy]
    DECISION{Capacity Decision}
    SCALEOUT[Create Instances]
    SCALEIN[Remove Instances]
    HEALTH[Health Checks]

    REQUESTS --> LB
    LB --> GROUP
    GROUP --> METRICS
    METRICS --> POLICY
    POLICY --> DECISION
    DECISION -->|Increase| SCALEOUT
    DECISION -->|Decrease| SCALEIN
    SCALEOUT --> HEALTH
    HEALTH --> GROUP
    SCALEIN --> GROUP
```

### 🖆 Autoscaling Does Not Trigger

Possible causes:

* Metric collection is disabled.
* Metric values are missing.
* Scaling threshold is too high.
* Scaling threshold is too low.
* Evaluation period is too long.
* Scaling policy is disabled.
* Minimum and maximum capacity are identical.
* Instance group has reached its maximum.
* Required permissions are missing.
* Scaling cooldown has not expired.

Investigation:

1. Inspect current instance count.
2. Verify minimum and maximum capacity.
3. Check the scaling policy.
4. Inspect the monitored metric.
5. Review metric timestamps.
6. Check threshold and evaluation period.
7. Inspect scaling activity history.
8. Verify permissions and quotas.

### 🖆 Autoscaling Triggers Too Frequently

Continuous scaling may result from:

* Thresholds that are too sensitive.
* Short evaluation periods.
* Missing cooldown settings.
* Unstable workload patterns.
* Incorrect metric aggregation.
* Delayed metric reporting.
* Insufficient scale-in stabilization.

Use hysteresis to avoid repeated scaling decisions around a single threshold.

For example:

| Action | CPU Threshold |
|---|---:|
| Scale out | Above 70% |
| Scale in | Below 35% |

These are illustrative values, not universal production defaults.

### 🖆 Scaling Cooldown

A cooldown or stabilization period prevents the autoscaler from reacting too aggressively to short-lived changes.

For example:

1. CPU increases.
2. Autoscaler creates additional VMs.
3. New VMs begin serving traffic.
4. CPU decreases.
5. The autoscaler waits for a stabilization period.
6. It evaluates whether scale-in is appropriate.

The exact behavior depends on the cloud provider and scaling policy.

### 🖆 Autoscaling Decision Workflow

```mermaid
flowchart TD
    METRIC[Collect Workload Metric]
    VALIDATE[Validate Metric Availability]
    THRESHOLD{Threshold Breached?}
    LIMIT{Capacity Limit Reached?}
    COOLDOWN{Cooldown Active?}
    SCALE[Execute Scaling Action]
    WAIT[Wait for Stabilization]
    HEALTH[Check Instance Health]
    COMPLETE[Update Desired Capacity]

    METRIC --> VALIDATE
    VALIDATE --> THRESHOLD
    THRESHOLD -->|No| WAIT
    THRESHOLD -->|Yes| LIMIT
    LIMIT -->|Yes| WAIT
    LIMIT -->|No| COOLDOWN
    COOLDOWN -->|Yes| WAIT
    COOLDOWN -->|No| SCALE
    SCALE --> HEALTH
    HEALTH --> COMPLETE
```

# 🗁 New Instance Provisioning Problems

### 🖆 Instances Fail to Launch

Common causes:

* Invalid machine image.
* Incorrect instance template.
* Missing permissions.
* Insufficient regional quota.
* Capacity unavailable.
* Invalid subnet configuration.
* Security group errors.
* Boot disk provisioning failure.
* Incorrect startup scripts.

Investigation checklist:

* Inspect instance launch activity.
* Review the image identifier.
* Validate instance template settings.
* Check network and subnet capacity.
* Verify security rules.
* Inspect IAM permissions.
* Check cloud quotas.
* Review startup logs.

### 🖆 Startup Script Failures

A VM may launch successfully but fail to configure its application.

Possible causes:

* Incorrect startup script.
* Missing packages.
* Repository connectivity failure.
* Invalid environment variables.
* Missing credentials.
* Incorrect file permissions.
* Application configuration errors.

Linux investigation:

```bash
sudo journalctl -u cloud-init
```

```bash
sudo cloud-init status --long
```

Inspect cloud-init output:

```bash
sudo tail -100 /var/log/cloud-init-output.log
```

Windows startup scripts should be investigated using the relevant provider extension logs, Windows event logs, and deployment configuration.

### 🖆 Instance Initialization Workflow

```mermaid
flowchart TD
    LAUNCH[Launch VM]
    BOOT[Operating System Boot]
    INIT[Run Initialization Script]
    DEPENDENCIES[Install Dependencies]
    CONFIGURE[Configure Application]
    HEALTH[Application Health Check]
    READY[Ready for Load Balancer]
    FAILURE[Initialization Failure]

    LAUNCH --> BOOT
    BOOT --> INIT
    INIT --> DEPENDENCIES
    DEPENDENCIES --> CONFIGURE
    CONFIGURE --> HEALTH
    HEALTH -->|Healthy| READY
    HEALTH -->|Unhealthy| FAILURE
    INIT -->|Error| FAILURE
    DEPENDENCIES -->|Error| FAILURE
```

# 🗁 Load Balancer and Autoscaling Problems

### 🖆 New Instances Are Not Receiving Traffic

Possible causes:

* Instances are not registered.
* Health checks are failing.
* Incorrect listener configuration.
* Incorrect backend port.
* Security rules block traffic.
* Application service is not running.
* Health endpoint returns an error.

Investigate:

1. Verify the instance is running.
2. Check target registration.
3. Inspect load balancer health checks.
4. Test the application port.
5. Verify firewall rules.
6. Inspect application logs.
7. Confirm successful health-check responses.

### 🖆 Health Check Configuration

A health check should test meaningful application readiness.

Example endpoint:

```http
GET /health
```

A basic response might be:

```json
{
  "status": "healthy"
}
```

For applications with dependencies, consider separate readiness and liveness checks.

* **Liveness:** Determines whether the process is functioning.
* **Readiness:** Determines whether the application can safely receive traffic.

Do not make a temporary downstream dependency failure trigger unnecessary instance replacement unless that behavior is intentional.

### 🖆 Load Balancer Integration

```mermaid
flowchart TD
    AUTOSCALER[Autoscaler]
    NEWVM[New VM Instance]
    BOOT[Application Startup]
    REGISTER[Register Target]
    HEALTH[Health Check]
    LB[Load Balancer]
    TRAFFIC[Incoming Traffic]

    AUTOSCALER --> NEWVM
    NEWVM --> BOOT
    BOOT --> REGISTER
    REGISTER --> HEALTH
    HEALTH -->|Healthy| LB
    HEALTH -->|Unhealthy| BOOT
    TRAFFIC --> LB
```

# 🗁 Scaling Performance Problems

### 🖆 Scaling Is Too Slow

Possible causes:

* Slow VM provisioning.
* Large operating system images.
* Lengthy startup scripts.
* Dependency installation during boot.
* Application initialization delays.
* Health-check delays.
* Insufficient available cloud capacity.

Optimization techniques:

* Use prebuilt machine images.
* Minimize startup dependencies.
* Optimize application initialization.
* Use appropriate health-check intervals.
* Maintain suitable minimum capacity.
* Pre-scale for predictable workload spikes.
* Use scheduled scaling where appropriate.

### 🖆 Scaling Does Not Improve Performance

Adding VMs does not always resolve application performance problems.

Potential bottlenecks include:

* Database capacity.
* Shared storage.
* External APIs.
* Network bandwidth.
* Connection pool limits.
* Session management.
* Distributed locks.
* Application-level serialization.

Example:

```mermaid
flowchart TD
    USERS[High Request Volume]
    LB[Load Balancer]
    VMS[Multiple Application VMs]
    DB[(Database)]
    DBLIMIT[Database Connection Limit]

    USERS --> LB
    LB --> VMS
    VMS --> DB
    DB --> DBLIMIT
```

If the database is already saturated, adding application VMs may increase database pressure instead of improving performance.

### 🖆 Identify the Actual Bottleneck

Measure:

* VM CPU utilization.
* VM memory utilization.
* Request latency.
* Database query latency.
* Database connection count.
* Network throughput.
* Queue depth.
* Application error rate.

Scale the resource that limits application throughput rather than scaling compute blindly.

# 🗁 Cloud Quotas and Capacity Problems

### 🖆 Compute Quota Limits

Cloud providers enforce limits on resources such as:

* Total vCPU allocation.
* VM instance count.
* Regional compute capacity.
* Public IP addresses.
* Network interfaces.
* Disk capacity.
* Autoscaling group limits.

When an autoscaler reaches a quota, additional instances may fail to launch.

### 🖆 Quota Investigation

Review:

1. Current resource consumption.
2. Regional quota.
3. Available quota.
4. Requested instance size.
5. Autoscaling maximum capacity.
6. Provider operation errors.

Request quota increases when justified by workload requirements.

### 🖆 Capacity Availability

Quota availability and physical infrastructure availability are different concerns.

A deployment may have sufficient quota but still fail because the requested VM type is unavailable in a particular zone.

Possible responses include:

* Selecting another supported VM size.
* Using another availability zone.
* Using an alternative VM family.
* Adjusting placement requirements.
* Using provider-supported capacity reservation options.

# 🗁 Cloud Provider Scaling Diagnostics

### 🖆 AWS EC2 Auto Scaling

Important diagnostic areas:

* Auto Scaling group activity history.
* Desired capacity.
* Minimum and maximum size.
* Scaling policies.
* CloudWatch metrics.
* Launch templates.
* Instance health.
* Load balancer target health.
* Service quotas.

AWS CLI examples:

Describe an Auto Scaling group:

```bash
aws autoscaling describe-auto-scaling-groups \
  --auto-scaling-group-names my-asg
```

Inspect scaling activities:

```bash
aws autoscaling describe-scaling-activities \
  --auto-scaling-group-name my-asg
```

Inspect scaling policies:

```bash
aws autoscaling describe-policies \
  --auto-scaling-group-name my-asg
```

Update capacity:

```bash
aws autoscaling update-auto-scaling-group \
  --auto-scaling-group-name my-asg \
  --min-size 2 \
  --max-size 8 \
  --desired-capacity 3
```

### 🖆 Microsoft Azure VM Scale Sets

Important diagnostic areas:

* VM Scale Set capacity.
* Autoscale settings.
* Scaling activity logs.
* Metric alerts.
* Instance health.
* VM extensions.
* Load balancer health probes.
* Resource quotas.

Azure CLI examples:

Show VM Scale Set information:

```bash
az vmss show \
  --resource-group my-resource-group \
  --name my-vmss
```

List instances:

```bash
az vmss list-instances \
  --resource-group my-resource-group \
  --name my-vmss
```

Update capacity:

```bash
az vmss scale \
  --resource-group my-resource-group \
  --name my-vmss \
  --new-capacity 4
```

### 🖆 Google Cloud Managed Instance Groups

Important diagnostic areas:

* Instance group target size.
* Autoscaling policy.
* Autoscaling metrics.
* Instance template.
* Instance health.
* Autohealing configuration.
* Regional and zonal capacity.
* Quotas.

Google Cloud CLI examples:

Describe a managed instance group:

```bash
gcloud compute instance-groups managed describe my-group \
  --zone=asia-south1-a
```

List managed instances:

```bash
gcloud compute instance-groups managed list-instances my-group \
  --zone=asia-south1-a
```

Resize the group:

```bash
gcloud compute instance-groups managed resize my-group \
  --size=4 \
  --zone=asia-south1-a
```

# 🗁 Scaling Testing and Validation

### 🖆 Load Testing

Load testing helps determine whether scaling policies respond correctly to workload changes.

Measure:

* Requests per second.
* Concurrent users.
* Average response time.
* p95 and p99 latency.
* CPU utilization.
* Memory utilization.
* Instance count.
* Error rate.
* Database performance.

Use controlled tests in an environment where the workload and cost impact are understood.

### 🖆 Scaling Test Workflow

```mermaid
flowchart TD
    PREPARE[Prepare Test Environment]
    BASELINE[Measure Baseline Performance]
    LOAD[Generate Controlled Load]
    METRIC[Observe Scaling Metrics]
    SCALE[Verify Scale-Out]
    HEALTH[Verify New Instance Health]
    TRAFFIC[Verify Traffic Distribution]
    REDUCE[Reduce Test Load]
    SCALEIN[Verify Scale-In]
    REPORT[Document Results]

    PREPARE --> BASELINE
    BASELINE --> LOAD
    LOAD --> METRIC
    METRIC --> SCALE
    SCALE --> HEALTH
    HEALTH --> TRAFFIC
    TRAFFIC --> REDUCE
    REDUCE --> SCALEIN
    SCALEIN --> REPORT
```

### 🖆 Scaling Validation Checklist

* [ ] Minimum capacity is correct.
* [ ] Maximum capacity is correct.
* [ ] Desired capacity is correct.
* [ ] Scaling metrics are available.
* [ ] Scale-out thresholds are correct.
* [ ] Scale-in thresholds are correct.
* [ ] Cooldown or stabilization settings are appropriate.
* [ ] New instances initialize successfully.
* [ ] Health checks pass.
* [ ] Load balancer registration works.
* [ ] Application performance improves.
* [ ] Scale-in does not interrupt active requests.
* [ ] Cloud quota is sufficient.
* [ ] Costs remain within the expected budget.

# 🗁 Scaling Best Practices

### 🖆 Architecture Practices

* Design application instances to be stateless where practical.
* Separate application and database scaling.
* Use load balancers.
* Avoid single-instance dependencies.
* Use distributed session storage when necessary.
* Apply graceful shutdown handling.
* Protect shared dependencies from excessive concurrency.

### 🖆 Autoscaling Practices

* Use workload-relevant metrics.
* Set minimum and maximum capacity deliberately.
* Configure suitable scale-out thresholds.
* Use stable scale-in conditions.
* Allow enough time for initialization.
* Use health checks that represent actual readiness.
* Test scaling behavior before production.
* Monitor scaling activity and failures.

### 🖆 Cost Practices

* Avoid unnecessary minimum capacity.
* Set maximum capacity limits.
* Use scheduled scaling for predictable demand.
* Remove unused instances.
* Monitor instance utilization.
* Review scaling activity history.
* Evaluate cost alongside application performance.

### 🖆 Reliability Practices

* Maintain sufficient baseline capacity.
* Use multiple availability zones where appropriate.
* Configure health checks.
* Use instance replacement policies carefully.
* Test failure and recovery scenarios.
* Monitor downstream dependencies.
* Maintain quota headroom.

# 🗁 Practical Labs

### 🖆 Lab: Troubleshoot a Failed VM Resize

Tasks:

* Deploy a test VM.
* Record its original size.
* Attempt a supported resize.
* Inspect operation errors.
* Check regional quota.
* Verify compatibility.
* Complete a successful resize.
* Validate guest operating system resources.

Deliverables:

* VM configuration.
* Operation error details.
* Diagnostic evidence.
* Successful resize verification.

### 🖆 Lab: Configure CPU-Based Autoscaling

Tasks:

* Create an instance group.
* Deploy an application.
* Configure a load balancer.
* Configure CPU-based scaling.
* Generate controlled workload.
* Observe scale-out.
* Reduce workload.
* Observe scale-in.

Deliverables:

* Autoscaling policy.
* Monitoring metrics.
* Scaling activity history.
* Performance test results.

### 🖆 Lab: Investigate Failed Instance Provisioning

Tasks:

* Create an instance template.
* Configure an instance group.
* Introduce a controlled startup configuration failure.
* Observe instance health.
* Inspect startup logs.
* Correct the configuration.
* Verify successful provisioning.

Deliverables:

* Instance template.
* Startup logs.
* Failure analysis.
* Corrected deployment.

### 🖆 Lab: Troubleshoot Load Balancer Registration

Tasks:

* Deploy multiple application VMs.
* Register instances with a load balancer.
* Configure health checks.
* Introduce an application health-check failure.
* Inspect target health.
* Correct the application or health endpoint.
* Verify traffic distribution.

Deliverables:

* Load balancer configuration.
* Health-check results.
* Application logs.
* Traffic verification.

### 🖆 Lab: Identify a Database Bottleneck

Tasks:

* Deploy a multi-VM application.
* Generate controlled requests.
* Monitor VM and database metrics.
* Increase application VM capacity.
* Observe database connection behavior.
* Identify the limiting dependency.
* Implement a suitable connection or database optimization.
* Repeat the performance test.

Deliverables:

* Baseline performance.
* Scaling test results.
* Database metrics.
* Bottleneck analysis.
* Optimization report.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is the difference between vertical and horizontal scaling?
2. Why can a VM resize operation fail?
3. What is the purpose of an autoscaling policy?
4. Which metrics can trigger VM autoscaling?
5. What does it mean when an autoscaling group reaches maximum capacity?
6. Why might autoscaling fail even when CPU utilization is high?
7. What is scaling cooldown?
8. How can unstable thresholds cause repeated scaling?
9. Why might newly launched instances fail health checks?
10. What is the role of a launch template?
11. Why can startup scripts cause scaling delays?
12. How does a load balancer interact with autoscaling?
13. Why does adding application VMs not always improve performance?
14. What is the difference between a compute quota and physical capacity availability?
15. How can database connection limits affect horizontal scaling?
16. Which AWS CLI command displays Auto Scaling activities?
17. How can Azure VM Scale Set capacity be changed?
18. Which command resizes a Google Cloud managed instance group?
19. Why is load testing important for validating scaling policies?
20. How can maximum capacity limits help control cloud costs?

### 🖆 Practical Assignment

Design and troubleshoot an autoscaling web application deployed across multiple availability zones.

Requirements:

* Deploy a web application on cloud VMs.
* Configure a load balancer.
* Create an instance group.
* Configure minimum, maximum, and desired capacity.
* Configure CPU-based autoscaling.
* Implement application health checks.
* Configure startup scripts.
* Monitor CPU, memory, latency, and error rates.
* Test scale-out and scale-in.
* Simulate failed instance provisioning.
* Investigate quota restrictions.
* Identify a downstream database bottleneck.
* Document corrective actions.

Deliverables:

* Mermaid architecture diagram.
* VM and instance group configuration.
* Autoscaling policy.
* Load balancer configuration.
* Monitoring dashboard.
* Load test report.
* Failure investigation report.
* Cost analysis.
* Troubleshooting runbook.

# 🗁 Summary

VM scaling troubleshooting requires understanding compute allocation, autoscaling policies, instance provisioning, load balancing, application readiness, cloud quotas, and downstream dependencies.

Vertical scaling failures commonly involve VM compatibility, regional quotas, and resize requirements. Horizontal scaling failures often involve metrics, policies, provisioning, health checks, and instance limits.

Successful scaling should be validated through controlled load testing and end-to-end application monitoring. The objective is not simply to increase VM capacity, but to maintain application performance, availability, and cost efficiency.
