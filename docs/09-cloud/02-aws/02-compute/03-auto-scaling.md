# Amazon EC2 Auto Scaling

**Amazon EC2 Auto Scaling** is an AWS service that automatically adjusts the number of EC2 instances in an application based on demand, defined schedules, or health conditions.

It helps maintain application availability, handle changing workloads, and optimize infrastructure costs by adding or removing instances as required.

Instead of manually launching and terminating EC2 instances, Auto Scaling manages the desired capacity of an application according to configured policies.

# 🗁 What Is Auto Scaling?

Auto Scaling is the process of automatically increasing or decreasing computing resources based on workload requirements.

For example, consider an e-commerce application:

* During normal hours, it needs 2 EC2 instances.
* During a promotional campaign, traffic increases significantly.
* Auto Scaling launches additional instances to handle the increased demand.
* When traffic decreases, unnecessary instances are terminated.

This allows the application to respond dynamically without requiring administrators to manually manage instance capacity.

# 🗁 Why Use EC2 Auto Scaling?

EC2 Auto Scaling provides several important benefits.

**High availability**

It can replace unhealthy instances and maintain the desired number of running instances.

**Scalability**

It automatically adjusts instance capacity according to application demand.

**Cost optimization**

It can reduce the number of running instances when demand decreases.

**Fault tolerance**

It can distribute instances across multiple Availability Zones and replace instances that become unhealthy.

**Automated infrastructure management**

It reduces manual intervention in launching, monitoring, and terminating EC2 instances.

# 🗁 EC2 Auto Scaling Components

An Auto Scaling implementation consists of several important components.

**Auto Scaling Group (ASG)**

An Auto Scaling Group is a logical collection of EC2 instances managed together.

It defines the capacity boundaries and configuration for the instances.

An Auto Scaling Group maintains the desired capacity and attempts to replace instances that become unhealthy.

**Launch Template**

A launch template defines how new EC2 instances should be created.

It can specify:

* AMI ID.
* Instance type.
* Key pair.
* Security groups.
* Storage configuration.
* IAM instance profile.
* Network configuration.
* User data scripts.

Auto Scaling Groups commonly use launch templates to create instances consistently.

**Scaling Policies**

Scaling policies determine when and how an Auto Scaling Group changes its capacity.

For example:

* Add instances when CPU utilization increases.
* Remove instances when CPU utilization decreases.
* Maintain a target average CPU utilization.

**Health Checks**

Health checks determine whether instances are healthy.

Auto Scaling can use EC2 health checks and, when configured with Elastic Load Balancing, load balancer health checks.

Unhealthy instances can be replaced automatically.

# 🗁 Auto Scaling Group Capacity

An Auto Scaling Group uses three primary capacity settings.

**Minimum Capacity**

The minimum number of instances that the group should maintain.

**Maximum Capacity**

The maximum number of instances that the group is allowed to launch.

**Desired Capacity**

The target number of instances that the group should maintain.

For example:

```text
Minimum Capacity: 2
Desired Capacity: 3
Maximum Capacity: 8
```

This configuration means:

* The group should maintain at least 2 instances.
* The target capacity is 3 instances.
* The group can scale out to a maximum of 8 instances.

```mermaid
flowchart TD
    A["Auto Scaling Group"] --> B["Minimum: 2"]
    A --> C["Desired: 3"]
    A --> D["Maximum: 8"]
    C --> E["Maintain Target Capacity"]
    E --> F["Scale Out When Required"]
    E --> G["Scale In When Demand Decreases"]
```

# 🗁 Scaling Types

AWS supports different scaling approaches for EC2 Auto Scaling.

**Dynamic Scaling**

Dynamic scaling adjusts capacity based on changing application conditions.

Common dynamic scaling policies include:

* Target tracking scaling.
* Step scaling.
* Simple scaling.

**Target Tracking Scaling**

Target tracking scaling attempts to maintain a specified metric near a target value.

For example, an administrator can configure a target average CPU utilization of 50%.

If average CPU utilization rises above the target, Auto Scaling can add instances. When utilization decreases, it can remove instances.

Typical metrics include:

* Average CPU utilization.
* Average network traffic.
* Application-specific CloudWatch metrics.

**Step Scaling**

Step scaling adjusts capacity based on CloudWatch alarm thresholds and configured adjustment steps.

For example:

| CPU Utilization | Scaling Action |
|---|---|
| Above 60% | Add 1 instance |
| Above 75% | Add 2 instances |
| Above 90% | Add 3 instances |

Step scaling allows different scaling adjustments depending on the severity of the metric.

**Simple Scaling**

Simple scaling uses a single scaling adjustment in response to a CloudWatch alarm.

It generally uses a cooldown period to allow the group to stabilize before another scaling activity.

For more flexible scaling behavior, target tracking and step scaling are commonly preferred.

**Scheduled Scaling**

Scheduled scaling changes capacity according to a predefined schedule.

For example:

* Increase capacity at 8:00 AM.
* Maintain higher capacity during business hours.
* Reduce capacity at 8:00 PM.

Scheduled scaling is useful when workload patterns are predictable.

**Predictive Scaling**

Predictive scaling uses historical workload patterns to forecast future demand.

It can proactively adjust capacity before expected traffic increases.

It is useful for applications with recurring and predictable workload patterns.

# 🗁 Scale Out and Scale In

Auto Scaling performs two major capacity operations.

**Scale Out**

Scale out means increasing the number of EC2 instances.

It happens when additional capacity is required.

Example:

```text
Before Scaling:
EC2 Instances = 2

After Scale Out:
EC2 Instances = 5
```

**Scale In**

Scale in means decreasing the number of EC2 instances.

It happens when fewer resources are required.

Example:

```text
Before Scaling:
EC2 Instances = 5

After Scale In:
EC2 Instances = 2
```

```mermaid
flowchart TD
    A["Monitor Application Metrics"] --> B{"Is Capacity Sufficient?"}
    B -->|No| C["Scale Out"]
    B -->|Yes| D{"Is Capacity Excessive?"}
    D -->|Yes| E["Scale In"]
    D -->|No| F["Maintain Capacity"]
    C --> G["Update Auto Scaling Group"]
    E --> G
    F --> A
    G --> A
```

# 🗁 Auto Scaling Lifecycle

An EC2 instance managed by an Auto Scaling Group passes through different lifecycle states.

Common lifecycle states include:

* Pending.
* Pending:Wait.
* Pending:Proceed.
* InService.
* Terminating.
* Terminating:Wait.
* Terminating:Proceed.
* Standby.
* Detaching.
* Detached.

The lifecycle depends on the operation being performed.

A simplified instance lifecycle is:

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> InService
    InService --> Terminating
    Terminating --> [*]
    InService --> Standby
    Standby --> InService
```

**Pending**

The instance is being launched and initialized.

**InService**

The instance is active and managed as part of the Auto Scaling Group's capacity.

**Terminating**

The instance is being removed from the group and terminated.

**Standby**

The instance is temporarily removed from active service while remaining associated with the Auto Scaling Group.

# 🗁 Availability Zone Distribution

Auto Scaling Groups can distribute EC2 instances across multiple Availability Zones within an AWS Region.

For example:

```mermaid
flowchart TD
    A["Auto Scaling Group"] --> B["Availability Zone A"]
    A --> C["Availability Zone B"]
    A --> D["Availability Zone C"]
    B --> E["EC2 Instance"]
    B --> F["EC2 Instance"]
    C --> G["EC2 Instance"]
    D --> H["EC2 Instance"]
```

Distributing instances across Availability Zones improves fault tolerance.

If one Availability Zone experiences an issue, instances in other Availability Zones can continue serving application traffic.

Auto Scaling can also attempt to rebalance instances across the selected Availability Zones.

# 🗁 Health Checks and Instance Replacement

Auto Scaling continuously evaluates the health of instances according to configured health checks.

It can use:

**EC2 Health Checks**

These check the health status reported by the EC2 service.

**Elastic Load Balancing Health Checks**

When an Auto Scaling Group is associated with a load balancer, it can use load balancer health information to identify unhealthy instances.

When an instance is marked unhealthy, Auto Scaling can terminate and replace it.

Example:

```mermaid
flowchart TD
    A["Auto Scaling Group"] --> B["Monitor Instance Health"]
    B --> C{"Instance Healthy?"}
    C -->|Yes| D["Continue Running"]
    C -->|No| E["Mark Instance Unhealthy"]
    E --> F["Terminate Instance"]
    F --> G["Launch Replacement"]
    G --> H["Register New Instance"]
    H --> B
    D --> B
```

Health checks help maintain the desired capacity of an application, but they do not automatically guarantee that the application itself is functioning correctly. Application-level health checks should be designed appropriately.

# 🗁 Creating an Auto Scaling Group

Creating an Auto Scaling Group generally involves the following steps:

1. Prepare an AMI or select an existing AMI.
2. Create an EC2 launch template.
3. Define the instance type and security configuration.
4. Select the VPC and subnets.
5. Create an Auto Scaling Group.
6. Configure minimum, desired, and maximum capacity.
7. Configure health checks.
8. Optionally attach an Elastic Load Balancer.
9. Configure scaling policies.
10. Monitor scaling activities.

# 🗁 Creating a Launch Template Using AWS CLI

The following example creates a launch template:

```bash
aws ec2 create-launch-template \
  --launch-template-name web-server-template \
  --version-description "Initial web server configuration" \
  --launch-template-data '{
    "ImageId": "ami-0123456789abcdef0",
    "InstanceType": "t3.micro",
    "SecurityGroupIds": ["sg-0123456789abcdef0"]
  }' \
  --region us-east-1
```

The AMI ID and security group ID are placeholders. Replace them with valid resources in your AWS account and Region.

# 🗁 Creating an Auto Scaling Group Using AWS CLI

Create an Auto Scaling Group using the launch template:

```bash
aws autoscaling create-auto-scaling-group \
  --auto-scaling-group-name web-server-asg \
  --launch-template "LaunchTemplateName=web-server-template,Version=1" \
  --min-size 2 \
  --max-size 8 \
  --desired-capacity 3 \
  --vpc-zone-identifier "subnet-11111111,subnet-22222222" \
  --health-check-type EC2 \
  --health-check-grace-period 300 \
  --region us-east-1
```

Important parameters:

* `--auto-scaling-group-name`: Name of the Auto Scaling Group.
* `--launch-template`: Launch template used to create instances.
* `--min-size`: Minimum group capacity.
* `--max-size`: Maximum group capacity.
* `--desired-capacity`: Target capacity.
* `--vpc-zone-identifier`: Subnets in which instances can launch.
* `--health-check-type`: Health check source.
* `--health-check-grace-period`: Time allowed for a new instance to initialize before health checks can cause replacement.

# 🗁 Updating Auto Scaling Group Capacity

You can update the desired capacity using the AWS CLI.

```bash
aws autoscaling set-desired-capacity \
  --auto-scaling-group-name web-server-asg \
  --desired-capacity 5 \
  --region us-east-1
```

This requests that the group maintain five instances, subject to its minimum and maximum capacity settings.

To update the minimum and maximum capacity:

```bash
aws autoscaling update-auto-scaling-group \
  --auto-scaling-group-name web-server-asg \
  --min-size 2 \
  --max-size 10 \
  --region us-east-1
```

# 🗁 Target Tracking Scaling Policy

A target tracking policy can maintain average CPU utilization near a defined target.

Example:

```bash
aws autoscaling put-scaling-policy \
  --auto-scaling-group-name web-server-asg \
  --policy-name cpu-target-tracking \
  --policy-type TargetTrackingScaling \
  --target-tracking-configuration '{
    "PredefinedMetricSpecification": {
      "PredefinedMetricType": "ASGAverageCPUUtilization"
    },
    "TargetValue": 50.0
  }' \
  --region us-east-1
```

This policy attempts to maintain average CPU utilization around 50%.

AWS manages the scaling adjustments required to approach the target.

# 🗁 Scheduled Scaling Policy

Scheduled scaling is useful when capacity requirements follow a predictable schedule.

Example:

```bash
aws autoscaling put-scheduled-update-group-action \
  --auto-scaling-group-name web-server-asg \
  --scheduled-action-name increase-business-hours-capacity \
  --recurrence "0 8 * * MON-FRI" \
  --min-size 3 \
  --max-size 10 \
  --desired-capacity 6 \
  --region us-east-1
```

This example configures a recurring scheduled action for weekdays.

The schedule uses the time-zone rules documented for EC2 Auto Scaling scheduled actions. Confirm the intended time zone before using a schedule in production.

# 🗁 Monitoring Auto Scaling

Amazon CloudWatch provides metrics and monitoring capabilities for Auto Scaling Groups.

Important metrics include:

* GroupDesiredCapacity.
* GroupInServiceInstances.
* GroupPendingInstances.
* GroupTerminatingInstances.
* GroupTotalInstances.
* GroupMinSize.
* GroupMaxSize.

These metrics help administrators understand the capacity and lifecycle of an Auto Scaling Group.

You can also inspect scaling activities through the AWS CLI:

```bash
aws autoscaling describe-scaling-activities \
  --auto-scaling-group-name web-server-asg \
  --region us-east-1
```

To inspect Auto Scaling Groups:

```bash
aws autoscaling describe-auto-scaling-groups \
  --auto-scaling-group-names web-server-asg \
  --region us-east-1
```

Monitoring helps identify:

* Unexpected scale-out events.
* Unexpected scale-in events.
* Failed instance launches.
* Capacity limitations.
* Unhealthy instances.
* Scaling policy behavior.

# 🗁 Auto Scaling With Elastic Load Balancing

Auto Scaling is commonly integrated with Elastic Load Balancing.

The load balancer distributes incoming traffic across healthy EC2 instances, while Auto Scaling adjusts the number of instances based on demand.

```mermaid
flowchart TD
    A["Internet Users"] --> B["Application Load Balancer"]
    B --> C["Target Group"]
    C --> D["EC2 Instance 1"]
    C --> E["EC2 Instance 2"]
    C --> F["EC2 Instance 3"]
    G["Auto Scaling Group"] --> D
    G --> E
    G --> F
    H["CloudWatch Metrics"] --> G
    G --> I["Launch or Terminate Instances"]
```

Benefits of this architecture include:

* Automatic capacity adjustment.
* Traffic distribution.
* Health-based instance replacement.
* Better availability.
* Reduced manual operations.

# 🗁 Auto Scaling Best Practices

**Set appropriate capacity limits**

Choose minimum, desired, and maximum capacity based on application requirements and available resources.

**Use multiple Availability Zones**

Distribute instances across multiple Availability Zones to improve resilience.

**Use launch templates**

Standardize instance configuration through reusable launch templates.

**Choose suitable scaling metrics**

Use metrics that represent actual application demand, such as CPU utilization, request count, or queue depth.

**Configure health checks correctly**

Ensure that health checks identify genuinely unhealthy instances without replacing instances that are still initializing.

**Use cooldown and warmup settings appropriately**

Allow instances time to initialize and workloads time to stabilize before evaluating subsequent scaling actions.

**Monitor scaling activities**

Review scaling events, CloudWatch metrics, and failed instance launches.

**Avoid overly aggressive scaling**

Scaling policies should respond to meaningful changes in workload rather than temporary metric fluctuations.

**Protect application data**

Applications should not depend on local instance storage for data that must survive instance replacement.

**Use graceful termination**

Configure application shutdown and load balancer deregistration behavior so that in-flight requests and background tasks can finish appropriately.

# 🗁 Common Auto Scaling Problems

**Instances are not launching**

Possible causes:

* Invalid launch template configuration.
* Invalid AMI ID.
* Insufficient EC2 capacity.
* Missing IAM permissions.
* Invalid subnet configuration.
* Instance type restrictions.
* Service quotas.

Review Auto Scaling activity history and EC2 launch errors.

**Auto Scaling does not scale out**

Possible causes:

* Scaling policy is not configured correctly.
* CloudWatch alarm conditions are not met.
* Desired capacity has already reached maximum capacity.
* The selected metric does not represent workload demand.
* Scaling policy cooldown or warmup behavior delays another action.

**Instances are frequently terminated**

Possible causes:

* Incorrect health check configuration.
* Application initialization takes longer than the health check grace period.
* Load balancer health checks fail.
* The application is unstable.
* Scaling policies cause repeated scale-in and scale-out behavior.

Review instance health, application logs, and scaling activities.

**Auto Scaling does not maintain the expected capacity**

Possible causes:

* Instances repeatedly fail health checks.
* Launch failures prevent replacement instances from becoming available.
* The desired capacity is outside the configured minimum and maximum limits.
* Account quotas or resource constraints prevent new instances from launching.

# 🗁 Practical Exercises

**Exercise: Create an Auto Scaling Group**

1. Create or select an EC2 launch template.
2. Select an AMI and instance type.
3. Create an Auto Scaling Group.
4. Configure minimum capacity as 1.
5. Configure desired capacity as 2.
6. Configure maximum capacity as 4.
7. Select subnets in at least two Availability Zones.
8. Verify that the instances launch successfully.

**Exercise: Test Scale Out**

1. Configure a target tracking scaling policy.
2. Set a CPU utilization target.
3. Generate CPU load on the application instances.
4. Observe CloudWatch metrics.
5. Check whether Auto Scaling launches additional instances.

**Exercise: Test Scale In**

1. Stop generating artificial load.
2. Allow the workload to decrease.
3. Monitor CPU utilization.
4. Observe the Auto Scaling Group.
5. Verify whether excess instances are terminated.

**Exercise: Test Instance Replacement**

1. Identify an instance managed by the Auto Scaling Group.
2. Terminate it manually.
3. Observe the Auto Scaling activity history.
4. Verify that a replacement instance is launched.
5. Confirm that the desired capacity is restored.

**Exercise: Integrate a Load Balancer**

1. Create an Application Load Balancer.
2. Create a target group.
3. Attach the target group to the Auto Scaling Group.
4. Configure application health checks.
5. Verify that traffic reaches healthy instances.
6. Test how the architecture responds when an instance becomes unhealthy.

# 🗁 Knowledge Check

* What is Amazon EC2 Auto Scaling?
* What is an Auto Scaling Group?
* What is the purpose of a launch template?
* What is the difference between minimum, desired, and maximum capacity?
* What is the difference between scale out and scale in?
* What is target tracking scaling?
* How does step scaling work?
* When should scheduled scaling be used?
* What is predictive scaling?
* How does Auto Scaling replace unhealthy instances?
* Why should instances be distributed across multiple Availability Zones?
* How does Auto Scaling integrate with Elastic Load Balancing?
* Which CloudWatch metrics help monitor an Auto Scaling Group?
* What is the purpose of an instance warmup period?
* How can you investigate failed scaling activities?

# 🗁 Summary

Amazon EC2 Auto Scaling automatically adjusts EC2 instance capacity according to application demand and configured scaling policies.

Important concepts include:

* Auto Scaling Groups.
* Launch templates.
* Minimum, desired, and maximum capacity.
* Dynamic, scheduled, and predictive scaling.
* Target tracking, step, and simple scaling policies.
* Scale-out and scale-in operations.
* Instance lifecycle and health checks.
* Availability Zone distribution.
* CloudWatch monitoring.
* Integration with Elastic Load Balancing.

EC2 Auto Scaling is a key component of resilient and cost-efficient AWS architectures.
