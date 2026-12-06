# Azure Virtual Machine Scale Sets

Azure Virtual Machine Scale Sets (VMSS) allow you to deploy, manage, and automatically scale a group of identical or similarly configured virtual machines.

VM Scale Sets are designed for applications that need to handle changing workloads, maintain availability, and distribute traffic across multiple VM instances.

Instead of creating and managing every virtual machine individually, you define a scale set configuration and Azure manages the VM instances as a group.

# 🗁 What Are Virtual Machine Scale Sets?

A Virtual Machine Scale Set is an Azure compute resource that manages a collection of virtual machines.

All instances in a scale set are created from a common configuration, which can define:

* Operating system image.
* VM size.
* Network configuration.
* Storage configuration.
* Extensions and initialization scripts.
* Authentication settings.
* Instance count.
* Scaling policies.

For example, an application might initially require two VM instances. During peak traffic, it may need ten instances. VMSS can automatically increase or decrease the number of instances based on configured rules.

# 🗁 Why Use VM Scale Sets?

VM Scale Sets help solve several infrastructure challenges:

* **Horizontal scaling:** Add or remove VM instances based on demand.
* **High availability:** Distribute instances across supported availability zones or fault domains.
* **Centralized management:** Manage a group of instances through one resource.
* **Load distribution:** Integrate with Azure Load Balancer or Application Gateway.
* **Automated deployment:** Provision instances using a common configuration.
* **Cost optimization:** Reduce instance count when demand decreases.

# 🗁 VM Scale Set Architecture

A typical VMSS architecture includes a scale set, multiple VM instances, a load balancer, and monitoring or autoscaling policies.

```mermaid
flowchart TB
    Users["Application Users"]
    LB["Azure Load Balancer"]
    VMSS["Virtual Machine Scale Set"]
    VM1["VM Instance 1"]
    VM2["VM Instance 2"]
    VM3["VM Instance 3"]
    Monitor["Azure Monitor"]
    Autoscale["Autoscale Rules"]

    Users --> LB
    LB --> VMSS
    VMSS --> VM1
    VMSS --> VM2
    VMSS --> VM3
    Monitor --> Autoscale
    Autoscale --> VMSS
```

The load balancer distributes incoming traffic across healthy instances. Azure Monitor provides metrics that can be used by autoscale rules to adjust the instance count.

# 🗁 Uniform and Flexible Orchestration

Azure VM Scale Sets support two orchestration modes.

**Uniform orchestration**

Uniform orchestration manages a group of identical VM instances using a consistent scale set model.

It is suitable when instances share the same configuration and lifecycle.

**Flexible orchestration**

Flexible orchestration provides greater control over individual VM instances while retaining scale set management capabilities.

It supports scenarios where instances may need more independent configuration and lifecycle management.

| Capability | Uniform | Flexible |
|---|---|---|
| Instance configuration | Consistent model | More individual flexibility |
| Instance management | Centrally managed | Greater individual control |
| Workload suitability | Homogeneous workloads | More diverse VM requirements |
| Scaling | Supported | Supported |
| Availability zone support | Supported where available | Supported where available |

Choose the orchestration mode according to the required VM lifecycle, deployment model, and management flexibility.

# 🗁 Scaling Concepts

VMSS supports two primary scaling approaches.

**Manual scaling**

An administrator explicitly changes the number of VM instances.

For example:

```text
Current instance count: 2
New instance count: 5
```

**Automatic scaling**

Azure adjusts the instance count based on configured metrics and schedules.

For example:

```text
CPU utilization > 75%
    Increase instance count

CPU utilization < 30%
    Decrease instance count
```

Actual scaling behavior depends on the configured thresholds, evaluation periods, cooldown periods, minimum and maximum capacity, and available resources.

# 🗁 Autoscaling Architecture

```mermaid
flowchart TD
    Start["Application Running"]
    Metrics["Collect VM Metrics"]
    Evaluate{"Evaluate Scaling Rules"}
    ScaleOut["Increase VM Instances"]
    ScaleIn["Decrease VM Instances"]
    Maintain["Maintain Current Capacity"]
    End["Continue Monitoring"]

    Start --> Metrics
    Metrics --> Evaluate
    Evaluate -->|"High demand"| ScaleOut
    Evaluate -->|"Low demand"| ScaleIn
    Evaluate -->|"Normal demand"| Maintain
    ScaleOut --> End
    ScaleIn --> End
    Maintain --> End
    End --> Metrics
```

Autoscaling can use metrics such as:

* Percentage CPU.
* Network traffic.
* Queue length through supported monitoring integrations.
* Application-specific metrics.
* Scheduled scaling conditions.

# 🗁 Creating a Resource Group

Authenticate with Azure:

```bash
az login
```

Select the required subscription:

```bash
az account set --subscription "SUBSCRIPTION_ID"
```

Create a resource group:

```bash
az group create \
  --name rg-vmss-lab \
  --location eastus
```

# 🗁 Creating a VM Scale Set

Create a Linux VM Scale Set:

```bash
az vmss create \
  --resource-group rg-vmss-lab \
  --name vmss-web \
  --image Ubuntu2204 \
  --vm-sku Standard_D2s_v5 \
  --instance-count 2 \
  --admin-username azureuser \
  --generate-ssh-keys \
  --upgrade-policy-mode Automatic \
  --load-balancer ""
```

This command creates a VM Scale Set with two instances.

The empty load balancer argument requests creation without the default load balancer configuration. A production deployment should explicitly configure the appropriate traffic distribution and health-probe architecture.

# 🗁 Inspecting a VM Scale Set

Show the scale set configuration:

```bash
az vmss show \
  --resource-group rg-vmss-lab \
  --name vmss-web \
  --output json
```

List scale sets:

```bash
az vmss list \
  --resource-group rg-vmss-lab \
  --output table
```

Retrieve the instance count:

```bash
az vmss show \
  --resource-group rg-vmss-lab \
  --name vmss-web \
  --query "sku.capacity" \
  --output tsv
```

# 🗁 Listing VM Scale Set Instances

List all instances:

```bash
az vmss list-instances \
  --resource-group rg-vmss-lab \
  --name vmss-web \
  --output table
```

Show details for an individual instance:

```bash
az vmss get-instance-view \
  --resource-group rg-vmss-lab \
  --name vmss-web \
  --instance-id 0 \
  --output json
```

Instance IDs are identifiers managed by the scale set. They should not be assumed to remain permanent across instance replacement or lifecycle operations.

# 🗁 Manually Scaling a VM Scale Set

Increase the number of instances:

```bash
az vmss scale \
  --resource-group rg-vmss-lab \
  --name vmss-web \
  --new-capacity 5
```

Decrease the number of instances:

```bash
az vmss scale \
  --resource-group rg-vmss-lab \
  --name vmss-web \
  --new-capacity 2
```

Verify the instance count:

```bash
az vmss show \
  --resource-group rg-vmss-lab \
  --name vmss-web \
  --query "sku.capacity" \
  --output tsv
```

Scaling down removes instances. Applications must be designed to handle instance termination without losing critical data or unfinished work.

# 🗁 Configuring Autoscale

Autoscale is configured through Azure Monitor autoscale settings associated with a supported scalable resource.

First, identify the scale set resource ID:

```bash
VMSS_ID=$(az vmss show \
  --resource-group rg-vmss-lab \
  --name vmss-web \
  --query id \
  --output tsv)
```

Create an autoscale setting:

```bash
az monitor autoscale create \
  --resource-group rg-vmss-lab \
  --name vmss-autoscale \
  --resource "$VMSS_ID" \
  --resource-type Microsoft.Compute/virtualMachineScaleSets \
  --min-count 2 \
  --max-count 10 \
  --count 2
```

This defines the minimum, maximum, and initial default capacity for the autoscale setting.

Add a scale-out rule based on CPU utilization:

```bash
az monitor autoscale rule create \
  --resource-group rg-vmss-lab \
  --autoscale-name vmss-autoscale \
  --condition "Percentage CPU > 75 avg 5m" \
  --scale out 1 \
  --cooldown 5
```

Add a scale-in rule:

```bash
az monitor autoscale rule create \
  --resource-group rg-vmss-lab \
  --autoscale-name vmss-autoscale \
  --condition "Percentage CPU < 30 avg 10m" \
  --scale in 1 \
  --cooldown 10
```

The rules increase or decrease capacity by one instance when their conditions are satisfied.

# 🗁 Autoscale Configuration Considerations

A production autoscale policy should define:

* Minimum instance count.
* Maximum instance count.
* Default instance count.
* Scale-out threshold.
* Scale-in threshold.
* Metric evaluation duration.
* Cooldown duration.
* Instance warm-up time where applicable.
* Scaling notifications.
* Scheduled scaling requirements.

Avoid configuring scale-in and scale-out thresholds too close together. Doing so can cause frequent capacity changes known as scaling oscillation.

# 🗁 Updating VM Scale Set Configuration

Update the VM size:

```bash
az vmss update \
  --resource-group rg-vmss-lab \
  --name vmss-web \
  --set virtualMachineProfile.hardwareProfile.vmSize=Standard_D4s_v5
```

Configuration changes may require an instance upgrade or reimage operation depending on the changed property and upgrade policy.

Inspect the upgrade policy:

```bash
az vmss show \
  --resource-group rg-vmss-lab \
  --name vmss-web \
  --query upgradePolicy \
  --output json
```

# 🗁 VM Scale Set Upgrade Policies

VM Scale Sets provide different ways to apply model changes to instances.

**Automatic upgrades**

Azure applies eligible model changes automatically according to the configured policy.

**Rolling upgrades**

Azure updates instances in batches, helping maintain application availability during upgrades.

**Manual upgrades**

An administrator controls when individual instances receive model changes.

The appropriate policy depends on application availability requirements, deployment controls, and the VMSS orchestration mode.

# 🗁 Application Deployment with VMSS

A scale set can use VM extensions and custom scripts to configure instances during provisioning.

A typical application deployment flow is:

```mermaid
flowchart TD
    Model["VMSS Model"]
    Provision["Provision VM Instance"]
    OS["Initialize Operating System"]
    Extension["Run VM Extensions"]
    Install["Install Application"]
    Health["Application Health Check"]
    Ready["Instance Ready"]
    Model --> Provision
    Provision --> OS
    OS --> Extension
    Extension --> Install
    Install --> Health
    Health --> Ready
```

For repeatable deployments, consider:

* Custom VM images.
* Azure Compute Gallery.
* Cloud-init for Linux initialization.
* Custom Script Extension.
* Configuration management tools.
* CI/CD pipelines.
* Application health probes.

# 🗁 Load Balancing and Health Probes

VMSS commonly integrates with Azure Load Balancer or Application Gateway.

A health probe determines whether an instance is healthy enough to receive traffic.

For example:

```text
HTTP endpoint: /health
Expected response: HTTP 200
Probe interval: Configured interval
Unhealthy instance: Removed from eligible traffic distribution
```

The application should expose a meaningful health endpoint that checks the dependencies necessary to serve requests.

A VM being powered on does not necessarily mean its application is healthy.

# 🗁 Availability Zone Distribution

VM Scale Sets can distribute instances across availability zones in supported Azure regions.

```mermaid
flowchart TB
    Region["Azure Region"]
    VMSS["VM Scale Set"]
    Region --> VMSS
    VMSS --> Zone1["Availability Zone 1"]
    VMSS --> Zone2["Availability Zone 2"]
    VMSS --> Zone3["Availability Zone 3"]
    Zone1 --> VM1["VM Instances"]
    Zone2 --> VM2["VM Instances"]
    Zone3 --> VM3["VM Instances"]
```

Zone distribution improves resilience against failures affecting an individual zone.

Considerations include:

* Regional zone availability.
* VM SKU availability in each zone.
* Load-balancing configuration.
* Application data replication.
* Health monitoring.
* Zone-aware deployment architecture.

# 🗁 Monitoring VM Scale Sets

Azure Monitor provides metrics and diagnostic capabilities for VMSS.

Useful monitoring areas include:

* CPU utilization.
* Network throughput.
* Disk performance.
* Instance health.
* Provisioning failures.
* Autoscale activity.
* Application response times.
* Load balancer health-probe status.

Review autoscale settings:

```bash
az monitor autoscale list \
  --resource-group rg-vmss-lab \
  --output table
```

Review autoscale history:

```bash
az monitor autoscale history list \
  --resource-group rg-vmss-lab \
  --autoscale-name vmss-autoscale \
  --output table
```

Use Azure Monitor alerts to notify administrators when capacity, performance, or availability thresholds are breached.

# 🗁 Common VMSS Troubleshooting

| Problem | Possible cause | Investigation |
|---|---|---|
| Instance provisioning fails | Invalid image, quota, or capacity | Inspect instance view and Activity Log |
| Autoscaling does not occur | Incorrect rule or metric configuration | Inspect autoscale settings and history |
| Instances receive no traffic | Load-balancer or probe configuration | Check backend health and NSG rules |
| Instances have inconsistent software | Configuration drift | Review VMSS model and extensions |
| Scaling is too frequent | Poor thresholds or cooldown | Review autoscale rules |
| Upgrade fails | Model or extension failure | Inspect instance status and deployment logs |
| Instance count does not increase | Maximum capacity or quota reached | Review limits and autoscale configuration |

List failed or unhealthy instances:

```bash
az vmss list-instances \
  --resource-group rg-vmss-lab \
  --name vmss-web \
  --query "[?provisioningState!='Succeeded']" \
  --output table
```

Inspect the Activity Log:

```bash
az monitor activity-log list \
  --resource-group rg-vmss-lab \
  --max-events 30 \
  --output table
```

# 🗁 VMSS Best Practices

* Define appropriate minimum and maximum capacity.
* Use autoscaling for variable workloads.
* Distribute instances across availability zones when appropriate.
* Integrate with a load balancer or application gateway.
* Configure meaningful health probes.
* Use consistent and version-controlled VM images.
* Automate application configuration.
* Monitor scaling activity and provisioning failures.
* Design applications to tolerate instance replacement.
* Avoid storing persistent application data only on VM-local disks.
* Use managed identities for Azure resource access.
* Apply least-privilege access controls.
* Test scale-out and scale-in behavior before production deployment.
* Set quotas and regional capacity requirements as part of capacity planning.

# 🗁 Practical Lab

**Objective:** Create a VM Scale Set, inspect its instances, scale it manually, and remove the resources.

**Step 1: Create a resource group**

```bash
az group create \
  --name rg-vmss-practice \
  --location eastus
```

**Step 2: Create a VM Scale Set**

```bash
az vmss create \
  --resource-group rg-vmss-practice \
  --name vmss-practice \
  --image Ubuntu2204 \
  --vm-sku Standard_D2s_v5 \
  --instance-count 2 \
  --admin-username labuser \
  --generate-ssh-keys
```

**Step 3: List instances**

```bash
az vmss list-instances \
  --resource-group rg-vmss-practice \
  --name vmss-practice \
  --output table
```

**Step 4: Increase capacity**

```bash
az vmss scale \
  --resource-group rg-vmss-practice \
  --name vmss-practice \
  --new-capacity 4
```

**Step 5: Verify the new capacity**

```bash
az vmss show \
  --resource-group rg-vmss-practice \
  --name vmss-practice \
  --query "sku.capacity" \
  --output tsv
```

**Step 6: Decrease capacity**

```bash
az vmss scale \
  --resource-group rg-vmss-practice \
  --name vmss-practice \
  --new-capacity 2
```

**Step 7: Delete the lab resources**

```bash
az group delete \
  --name rg-vmss-practice \
  --yes \
  --no-wait
```

# 🗁 Knowledge Check

1. What is an Azure Virtual Machine Scale Set?
2. How does VMSS differ from individually managed virtual machines?
3. What is the difference between Uniform and Flexible orchestration?
4. What is horizontal scaling?
5. What is the difference between manual scaling and autoscaling?
6. Which Azure service provides metric-based autoscaling?
7. Why are health probes important?
8. How can availability zones improve VMSS resilience?
9. What causes scaling oscillation?
10. Why should application instances avoid storing critical persistent data locally?

# 🗁 Official Documentation

* [Virtual Machine Scale Sets](https://learn.microsoft.com/azure/virtual-machine-scale-sets/overview)
* [Orchestration Modes](https://learn.microsoft.com/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-orchestration-modes)
* [Automatically Scale a Scale Set](https://learn.microsoft.com/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-autoscale-overview)
* [Autoscale Best Practices](https://learn.microsoft.com/azure/azure-monitor/autoscale/autoscale-best-practices)
* [Upgrade Policies](https://learn.microsoft.com/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-upgrade-policy)
* [Azure CLI VMSS Commands](https://learn.microsoft.com/cli/azure/vmss)
