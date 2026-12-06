# Managed Instance Groups

**Managed Instance Groups (MIGs)** are a Google Compute Engine feature that allows you to manage multiple identical virtual machine instances as a single logical group.

A managed instance group uses an instance template to create and maintain VM instances. Google Cloud can automatically replace unhealthy instances, scale the number of instances based on demand, and distribute instances across multiple zones.

MIGs are commonly used to deploy highly available, scalable, and resilient applications.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Understand Managed Instance Groups.
* Explain instance templates and their role in MIGs.
* Differentiate zonal and regional MIGs.
* Create and manage managed instance groups.
* Configure autoscaling and health checks.
* Understand autohealing and rolling updates.
* Configure load balancing with MIGs.
* Apply operational and security best practices.

# 🗁 What Are Managed Instance Groups?

A Managed Instance Group is a collection of VM instances managed as one unit.

Instead of creating and maintaining each VM individually, you define the desired configuration and instance count. Compute Engine manages the group according to that configuration.

For example, an application might initially require three web server instances.

```text
Managed Instance Group
│
├── web-server-1
├── web-server-2
└── web-server-3
```

If one instance becomes unhealthy, the MIG can recreate it.

If application traffic increases, autoscaling can increase the number of instances.

If traffic decreases, autoscaling can reduce the number of instances within the configured limits.

# 🗁 Managed Instance Group Architecture

A MIG uses an instance template to define how its VM instances should be created.

```mermaid
flowchart TD
    A["Google Cloud Project"]
    A --> B["Managed Instance Group"]
    B --> C["Instance Template"]
    C --> D["VM Instance 1"]
    C --> E["VM Instance 2"]
    C --> F["VM Instance 3"]

    B --> G["Autoscaling"]
    B --> H["Autohealing"]
    B --> I["Rolling Updates"]

    G --> J["Adjust Instance Count"]
    H --> K["Replace Unhealthy Instances"]
    I --> L["Update Instance Configuration"]
```

The MIG controller continuously works toward the desired group configuration.

# 🗁 Instance Templates

An instance template defines the configuration used to create VM instances.

It can specify:

* Machine type.
* Boot disk configuration.
* Operating system image.
* Network interfaces.
* Service account.
* Network tags.
* Metadata.
* Startup scripts.
* Scheduling and other supported VM settings.

Instance templates provide consistent configurations across instances.

Example: Create an instance template.

```bash
gcloud compute instance-templates create web-template \
  --machine-type=e2-medium \
  --image-family=debian-12 \
  --image-project=debian-cloud \
  --boot-disk-size=20GB \
  --tags=web-server
```

List instance templates:

```bash
gcloud compute instance-templates list
```

Describe a template:

```bash
gcloud compute instance-templates describe web-template
```

Delete a template:

```bash
gcloud compute instance-templates delete web-template
```

Instance templates are immutable. To change the configuration, create a new template and update the MIG to use it.

# 🗁 Types of Managed Instance Groups

Google Cloud supports two main MIG deployment models.

**Zonal Managed Instance Groups**

A zonal MIG manages instances within a single zone.

Example:

```text
Region: asia-south1
│
└── Zone: asia-south1-a
    │
    └── Managed Instance Group
        ├── VM 1
        ├── VM 2
        └── VM 3
```

Zonal MIGs are useful for workloads that require multiple instances within one zone.

However, they do not provide cross-zone instance distribution.

**Regional Managed Instance Groups**

A regional MIG manages instances across multiple zones within a region.

Example:

```text
Region: asia-south1
│
├── Zone: asia-south1-a
│   ├── VM 1
│   └── VM 2
│
├── Zone: asia-south1-b
│   ├── VM 3
│   └── VM 4
│
└── Zone: asia-south1-c
    └── VM 5
```

Regional MIGs improve availability by distributing instances across zones.

The actual distribution depends on the selected distribution policy, target size, available capacity, and configuration.

# 🗁 Zonal vs Regional MIG

| Feature | Zonal MIG | Regional MIG |
|---|---|---|
| Deployment scope | One zone | Multiple zones in one region |
| Instance distribution | Single zone | Across configured zones |
| Availability | Depends on one zone | Better zone-level resilience |
| Configuration | Zonal | Regional |
| Typical use case | Single-zone workloads | Highly available applications |

For production workloads requiring zone-level resilience, regional MIGs are generally preferable.

# 🗁 Creating a Zonal Managed Instance Group

First, create an instance template.

```bash
gcloud compute instance-templates create web-template \
  --machine-type=e2-medium \
  --image-family=debian-12 \
  --image-project=debian-cloud \
  --boot-disk-size=20GB
```

Create a zonal MIG:

```bash
gcloud compute instance-groups managed create web-mig \
  --template=web-template \
  --size=3 \
  --zone=asia-south1-a
```

This creates a group with a target size of three VM instances.

List managed instance groups:

```bash
gcloud compute instance-groups managed list
```

Inspect the group:

```bash
gcloud compute instance-groups managed describe web-mig \
  --zone=asia-south1-a
```

List instances in the group:

```bash
gcloud compute instance-groups managed list-instances web-mig \
  --zone=asia-south1-a
```

# 🗁 Creating a Regional Managed Instance Group

Create a regional MIG using an instance template:

```bash
gcloud compute instance-groups managed create web-regional-mig \
  --template=web-template \
  --size=3 \
  --region=asia-south1
```

Specify the distribution zones when required:

```bash
gcloud compute instance-groups managed create web-regional-mig \
  --template=web-template \
  --size=3 \
  --region=asia-south1 \
  --zones=asia-south1-a,asia-south1-b,asia-south1-c
```

Inspect the regional group:

```bash
gcloud compute instance-groups managed describe web-regional-mig \
  --region=asia-south1
```

List regional MIG instances:

```bash
gcloud compute instance-groups managed list-instances web-regional-mig \
  --region=asia-south1
```

# 🗁 Understanding Desired Instance Count

A MIG maintains a target number of instances.

For example:

```text
Target Size: 3

Current Instances:
├── VM 1: RUNNING
├── VM 2: RUNNING
└── VM 3: RUNNING
```

If an instance is deleted manually, the MIG can create a replacement to restore the target size.

For example:

```text
Target Size: 3

VM 1: RUNNING
VM 2: RUNNING
VM 3: DELETED

MIG creates a replacement instance.
```

This behavior helps maintain the desired capacity.

# 🗁 Resizing a Managed Instance Group

You can manually change the target size of a MIG.

Increase the group size:

```bash
gcloud compute instance-groups managed resize web-mig \
  --size=5 \
  --zone=asia-south1-a
```

Decrease the group size:

```bash
gcloud compute instance-groups managed resize web-mig \
  --size=2 \
  --zone=asia-south1-a
```

For a regional MIG:

```bash
gcloud compute instance-groups managed resize web-regional-mig \
  --size=6 \
  --region=asia-south1
```

Manual resizing changes the target size. If autoscaling is enabled, the autoscaler can subsequently adjust the group size according to its policy.

# 🗁 Autoscaling

Autoscaling automatically adjusts the number of VM instances according to workload demand.

It helps maintain application performance while avoiding unnecessary compute capacity.

Common autoscaling signals include:

* CPU utilization.
* Load balancing serving capacity.
* Cloud Monitoring metrics.
* Scheduling-based scaling configurations.

For example:

```text
Low Traffic
│
└── 2 VM Instances

Medium Traffic
│
└── 4 VM Instances

High Traffic
│
└── 8 VM Instances
```

A MIG autoscaler uses minimum and maximum instance counts to control scaling boundaries.

# 🗁 Configuring Autoscaling

Enable autoscaling for a zonal MIG:

```bash
gcloud compute instance-groups managed set-autoscaling web-mig \
  --zone=asia-south1-a \
  --min-num-replicas=2 \
  --max-num-replicas=10 \
  --target-cpu-utilization=0.60
```

This configuration sets:

* Minimum instances: 2.
* Maximum instances: 10.
* Target CPU utilization: 60%.

For a regional MIG:

```bash
gcloud compute instance-groups managed set-autoscaling web-regional-mig \
  --region=asia-south1 \
  --min-num-replicas=2 \
  --max-num-replicas=10 \
  --target-cpu-utilization=0.60
```

Inspect autoscaling configuration:

```bash
gcloud compute instance-groups managed describe web-mig \
  --zone=asia-south1-a
```

Disable autoscaling:

```bash
gcloud compute instance-groups managed stop-autoscaling web-mig \
  --zone=asia-south1-a
```

# 🗁 Autoscaling Architecture

```mermaid
flowchart TD
    A["Incoming Application Traffic"]
    A --> B["VM Workload"]
    B --> C["CPU Utilization Metrics"]
    C --> D["MIG Autoscaler"]
    D --> E{"Compare with Target"}
    E -->|"Above Target"| F["Increase VM Count"]
    E -->|"Below Target"| G["Decrease VM Count"]
    E -->|"Near Target"| H["Maintain Capacity"]
    F --> I["Updated MIG Capacity"]
    G --> I
    H --> I
```

Autoscaling is not instantaneous. It takes time to detect demand changes, create instances, initialize applications, and make them ready to serve traffic.

# 🗁 Health Checks

Health checks determine whether an application or VM is healthy.

They are particularly important when configuring autohealing and load balancing.

A health check can verify whether an application responds successfully on a specific port.

For example, an HTTP health check can monitor an application endpoint.

```text
Health Check
│
├── Target: Web Server
├── Protocol: HTTP
├── Port: 80
├── Path: /health
└── Expected Response: Successful HTTP response
```

Create an HTTP health check:

```bash
gcloud compute health-checks create http web-health-check \
  --port=80 \
  --request-path=/health
```

Describe the health check:

```bash
gcloud compute health-checks describe web-health-check
```

The health-check configuration used for autohealing is distinct from the health check used by a load balancer. Configure each according to its intended purpose.

# 🗁 Autohealing

Autohealing automatically recreates VM instances that fail the configured health checks for the required period.

For example:

```text
Managed Instance Group
│
├── VM 1: Healthy
├── VM 2: Unhealthy
└── VM 3: Healthy
        │
        ▼
Autohealing Controller
        │
        ▼
Recreate VM 2
        │
        ▼
Replacement VM
```

Configure autohealing for a zonal MIG:

```bash
gcloud compute instance-groups managed set-autohealing web-mig \
  --zone=asia-south1-a \
  --health-check=web-health-check \
  --initial-delay=300
```

The initial delay allows an instance time to initialize before autohealing begins evaluating its health.

Use an appropriate health-check interval, thresholds, and initial delay to avoid replacing instances that are simply starting slowly.

# 🗁 Rolling Updates

A rolling update gradually replaces existing VM instances with instances based on a new instance template.

It allows application infrastructure to be updated without replacing every instance simultaneously.

For example:

```text
Current Template: web-template-v1
New Template: web-template-v2

Initial State:
├── VM 1: v1
├── VM 2: v1
└── VM 3: v1

Rolling Update:
├── VM 1: v2
├── VM 2: v1
└── VM 3: v1

Final State:
├── VM 1: v2
├── VM 2: v2
└── VM 3: v2
```

Create a new instance template:

```bash
gcloud compute instance-templates create web-template-v2 \
  --machine-type=e2-medium \
  --image-family=debian-12 \
  --image-project=debian-cloud \
  --boot-disk-size=30GB
```

Update the MIG:

```bash
gcloud compute instance-groups managed rolling-action start-update web-mig \
  --zone=asia-south1-a \
  --version=template=web-template-v2
```

You can control the update policy with options such as:

* Maximum surge.
* Maximum unavailable instances.
* Replacement method.
* Minimum ready time.

Example:

```bash
gcloud compute instance-groups managed rolling-action start-update web-mig \
  --zone=asia-south1-a \
  --version=template=web-template-v2 \
  --max-surge=1 \
  --max-unavailable=0
```

This configuration allows one additional instance during the update while aiming to keep all existing capacity available.

# 🗁 Load Balancing with Managed Instance Groups

MIGs are commonly used as backends for Google Cloud load balancers.

A load balancer distributes incoming traffic across healthy VM instances.

```mermaid
flowchart TD
    A["Internet Users"]
    A --> B["Google Cloud Load Balancer"]
    B --> C["Backend Service"]
    C --> D["Managed Instance Group"]

    D --> E["Web VM 1"]
    D --> F["Web VM 2"]
    D --> G["Web VM 3"]

    E --> H["Application"]
    F --> I["Application"]
    G --> J["Application"]
```

This architecture provides:

* Traffic distribution.
* Health-based backend selection.
* Horizontal scaling.
* Instance replacement.
* Better availability.

For a load-balanced MIG, configure the appropriate backend service, health check, and instance group integration.

# 🗁 Updating a MIG Configuration

Instance templates are immutable, so configuration changes normally require a new template.

A typical update workflow is:

1. Create a new instance template.
2. Associate the new template with the MIG.
3. Start a rolling update.
4. Monitor instance replacement.
5. Verify application health.
6. Confirm the desired version is running.

Example:

```bash
gcloud compute instance-groups managed set-instance-template web-mig \
  --template=web-template-v2 \
  --zone=asia-south1-a
```

Changing the template association does not by itself guarantee that all existing instances are immediately replaced. Use a rolling update operation when you want to roll out the new template to the group.

# 🗁 Managing Managed Instance Groups

List managed instance groups:

```bash
gcloud compute instance-groups managed list
```

List instances:

```bash
gcloud compute instance-groups managed list-instances web-mig \
  --zone=asia-south1-a
```

Describe a group:

```bash
gcloud compute instance-groups managed describe web-mig \
  --zone=asia-south1-a
```

Resize a group:

```bash
gcloud compute instance-groups managed resize web-mig \
  --size=4 \
  --zone=asia-south1-a
```

Delete a group:

```bash
gcloud compute instance-groups managed delete web-mig \
  --zone=asia-south1-a
```

Deleting a MIG removes its managed VM instances by default. Review the deletion behavior and any required instance preservation options before performing this operation.

# 🗁 Managed Instance Groups Best Practices

**Use regional MIGs for resilient applications**

Distribute production instances across multiple zones when the workload requires zone-level availability.

**Use instance templates**

Maintain consistent VM configurations through versioned templates.

**Configure autoscaling**

Set minimum and maximum replica counts based on workload requirements and capacity constraints.

**Configure appropriate health checks**

Use application-level endpoints that accurately reflect readiness and health.

**Enable autohealing carefully**

Set suitable initial delays and health thresholds to prevent unnecessary instance replacement.

**Use rolling updates**

Deploy new configurations gradually and monitor application behavior.

**Integrate load balancing**

Distribute traffic across healthy instances rather than relying on individual VM addresses.

**Monitor scaling activity**

Track instance count, CPU utilization, health-check status, and application performance.

**Use least-privilege service accounts**

Assign only the permissions needed by applications running on MIG instances.

**Design applications for horizontal scaling**

Avoid depending on local instance state when instances may be replaced or scaled down.

# 🗁 Practical Lab: Create an Autoscaling Managed Instance Group

In this lab, you will create a zonal MIG, configure autoscaling, and inspect its instances.

**Requirements**

* Google Cloud project.
* Compute Engine API enabled.
* Google Cloud CLI installed and authenticated.
* Appropriate IAM permissions.
* Billing configured where required.

**Step 1: Select your project**

```bash
gcloud config set project hands-on-notes-dev
```

**Step 2: Configure the default zone**

```bash
gcloud config set compute/zone asia-south1-a
```

**Step 3: Create an instance template**

```bash
gcloud compute instance-templates create lab-web-template \
  --machine-type=e2-medium \
  --image-family=debian-12 \
  --image-project=debian-cloud \
  --boot-disk-size=20GB \
  --tags=web-server
```

**Step 4: Create a managed instance group**

```bash
gcloud compute instance-groups managed create lab-web-mig \
  --template=lab-web-template \
  --size=2 \
  --zone=asia-south1-a
```

**Step 5: Verify the instances**

```bash
gcloud compute instance-groups managed list-instances lab-web-mig \
  --zone=asia-south1-a
```

**Step 6: Configure autoscaling**

```bash
gcloud compute instance-groups managed set-autoscaling lab-web-mig \
  --zone=asia-south1-a \
  --min-num-replicas=2 \
  --max-num-replicas=5 \
  --target-cpu-utilization=0.60
```

**Step 7: Inspect the group**

```bash
gcloud compute instance-groups managed describe lab-web-mig \
  --zone=asia-south1-a
```

**Step 8: Observe the instance count**

```bash
gcloud compute instances list
```

**Step 9: Manually resize the group**

```bash
gcloud compute instance-groups managed resize lab-web-mig \
  --size=3 \
  --zone=asia-south1-a
```

If autoscaling is enabled, the autoscaler can later adjust the group size based on its policy.

**Step 10: Inspect the instances again**

```bash
gcloud compute instance-groups managed list-instances lab-web-mig \
  --zone=asia-south1-a
```

**Step 11: Clean up the resources**

Stop autoscaling:

```bash
gcloud compute instance-groups managed stop-autoscaling lab-web-mig \
  --zone=asia-south1-a
```

Delete the MIG:

```bash
gcloud compute instance-groups managed delete lab-web-mig \
  --zone=asia-south1-a
```

Delete the instance template:

```bash
gcloud compute instance-templates delete lab-web-template
```

**Expected Result**

You should have:

* Created an instance template.
* Created a managed instance group.
* Verified managed VM instances.
* Configured autoscaling.
* Changed the desired instance count.
* Cleaned up the resources.

# 🗁 Troubleshooting Common MIG Issues

| Problem | Possible Cause | Solution |
|---|---|---|
| MIG creation fails | Invalid instance template or unavailable resources | Verify template and zone configuration |
| Instances fail to start | Quota, capacity, image, or configuration issue | Inspect instance creation errors |
| Autoscaling does not increase capacity | Scaling metric or policy configuration issue | Review autoscaler configuration and metrics |
| Instances are repeatedly recreated | Health check failures | Inspect application readiness and health-check settings |
| Rolling update fails | Invalid template or insufficient capacity | Review update policy and instance creation errors |
| Group size changes unexpectedly | Autoscaler is adjusting the target size | Inspect autoscaling policy and metrics |
| Load balancer reports unhealthy backends | Backend health check or application issue | Verify health-check path, port, and firewall rules |
| Regional MIG has uneven distribution | Distribution policy or zone capacity | Review distribution policy and available capacity |

# 🗁 Knowledge Check

1. What is a Managed Instance Group?
2. What is an instance template?
3. Why are instance templates immutable?
4. What is the difference between zonal and regional MIGs?
5. How does a MIG maintain its desired instance count?
6. What is autoscaling?
7. Which metrics can be used for autoscaling?
8. What is the purpose of a health check?
9. How does autohealing work?
10. What is a rolling update?
11. Why should a production MIG be integrated with a load balancer?
12. Why should applications running in a MIG avoid relying on local instance state?

# 🗁 Official Documentation

* [Managed Instance Groups Overview](https://cloud.google.com/compute/docs/instance-groups)
* [Creating Managed Instance Groups](https://cloud.google.com/compute/docs/instance-groups/creating-groups-of-managed-instances)
* [Instance Templates](https://cloud.google.com/compute/docs/instance-templates)
* [Autoscaling Groups of Instances](https://cloud.google.com/compute/docs/autoscaler)
* [Autohealing in Managed Instance Groups](https://cloud.google.com/compute/docs/instance-groups/autohealing-in-migs)
* [Updating Managed Instance Groups](https://cloud.google.com/compute/docs/instance-groups/rolling-out-updates-to-managed-instance-groups)
* [Load Balancing with Instance Groups](https://cloud.google.com/load-balancing/docs/backend-service)
