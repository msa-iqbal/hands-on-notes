# Google Compute Engine

**Google Compute Engine (GCE)** is an Infrastructure as a Service (IaaS) offering from Google Cloud that provides virtual machines running on Google's global infrastructure.

Compute Engine allows developers, system administrators, and cloud architects to provision and manage virtual machines with configurable CPU, memory, storage, networking, and operating systems.

It provides control over the virtual machine environment while Google Cloud manages the underlying physical infrastructure.

Compute Engine is suitable for hosting web applications, APIs, databases, development environments, enterprise workloads, and distributed computing systems.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Understand Google Compute Engine and its architecture.
* Explain virtual machines and machine types.
* Understand VM regions and zones.
* Create and manage VM instances.
* Select operating system images.
* Configure disks and networking.
* Understand instance lifecycle operations.
* Connect to virtual machines using SSH.
* Monitor VM performance.
* Apply security and cost optimization practices.

# 🗁 What Is Google Compute Engine?

Google Compute Engine is a cloud computing service that provides virtual machines on demand.

A virtual machine is a software-based computer that runs an operating system and applications using virtualized hardware resources.

A Compute Engine VM includes configurable components such as:

* Virtual CPUs.
* Memory.
* Boot disks.
* Additional storage disks.
* Network interfaces.
* Operating system images.
* Firewall configurations.
* Service account identities.
* Machine metadata.

For example, a company can deploy a Linux virtual machine to host a Node.js application.

```text
Google Cloud Project
│
└── Compute Engine
    │
    └── VM Instance: web-server
        │
        ├── Operating System: Debian
        ├── Machine Type: e2-medium
        ├── vCPUs: 2
        ├── Memory: 4 GB
        ├── Boot Disk: Persistent Disk
        ├── Network: VPC
        └── External IP: Optional
```

The exact resources and capabilities depend on the selected machine type and configuration.

# 🗁 Compute Engine Architecture

Compute Engine provides virtualized compute resources through Google's infrastructure.

```mermaid
flowchart TD
    A["Google Cloud Infrastructure"]
    A --> B["Compute Engine Service"]
    B --> C["Region: asia-south1"]

    C --> D["Zone: asia-south1-a"]
    C --> E["Zone: asia-south1-b"]

    D --> F["VM Instance 1"]
    D --> G["VM Instance 2"]
    E --> H["VM Instance 3"]

    F --> I["Operating System"]
    G --> J["Operating System"]
    H --> K["Operating System"]

    I --> L["Applications"]
    J --> M["Applications"]
    K --> N["Applications"]
```

Each VM operates within a specific zone.

Applications can distribute multiple instances across different zones to improve availability.

# 🗁 Compute Engine Features

**Virtual machine provisioning**

Create virtual machines with configurable compute resources.

**Multiple operating systems**

Run supported Linux and Windows operating systems.

**Flexible machine types**

Choose different CPU and memory configurations.

**Persistent storage**

Attach persistent disks and supported high-performance storage options.

**Networking**

Connect VMs to VPC networks, subnetworks, firewall rules, and load balancers.

**Security integration**

Use IAM, service accounts, OS Login, and other security controls.

**Scaling**

Create multiple instances or use managed instance groups for scalable workloads.

**Monitoring**

Collect metrics and logs using Google Cloud observability services.

**Automation**

Manage VM infrastructure through the Console, CLI, APIs, and infrastructure-as-code tools.

# 🗁 Compute Engine Use Cases

Compute Engine supports many types of workloads.

| Use Case | Description |
|---|---|
| Web hosting | Host websites and web applications |
| API hosting | Run REST APIs and backend services |
| Databases | Deploy supported database engines |
| Development environments | Provide remote development machines |
| Enterprise applications | Run traditional business applications |
| Data processing | Execute compute-intensive workloads |
| Game servers | Host multiplayer server infrastructure |
| Hybrid infrastructure | Connect cloud workloads with on-premises systems |

Compute Engine is especially useful when applications require operating-system-level control or custom software configurations.

# 🗁 Creating a Virtual Machine

A Compute Engine VM can be created through the Google Cloud Console or Google Cloud CLI.

Before creating a VM, ensure that:

* A Google Cloud project exists.
* Compute Engine API is enabled.
* Billing is configured where required.
* The selected region and zone support the desired machine type.
* Appropriate IAM permissions are available.

Enable Compute Engine API:

```bash
gcloud services enable compute.googleapis.com
```

# 🗁 Creating a VM Using Google Cloud Console

```mermaid
flowchart TD
    A["Google Cloud Console"] --> B["Compute Engine"]
    B --> C["Create VM Instance"]

    C --> D["Machine Configuration"]
    C --> E["Operating System and Storage"]
    C --> F["Networking"]
    C --> G["Security"]
    C --> H["Management"]

    D --> I["Region and Zone"]
    D --> J["Machine Family and Type"]

    E --> K["Boot Disk Image"]
    E --> L["Disk Type and Size"]

    F --> M["VPC Network and Subnet"]
    F --> N["Firewall Rules"]

    G --> O["SSH Keys and Service Account"]
    G --> P["Access Scopes"]

    H --> Q["Automation and Availability"]

    I --> R["Review Configuration"]
    J --> R
    K --> R
    L --> R
    M --> R
    N --> R
    O --> R
    P --> R
    Q --> R

    R --> S["Create VM Instance"]
    S --> T["Running Virtual Machine"]
```

Follow these steps:

1. Open the Google Cloud Console.
2. Select your project.
3. Navigate to **Compute Engine**.
4. Open **VM instances**.
5. Select **Create instance**.
6. Enter a VM name.
7. Select a region and zone.
8. Choose a machine configuration.
9. Select an operating system image.
10. Configure the boot disk.
11. Configure networking and firewall options.
12. Review the configuration.
13. Select **Create**.

After creation, the VM appears in the VM instances list.

# 🗁 Creating a VM Using Google Cloud CLI

The `gcloud compute instances create` command creates Compute Engine virtual machines.

Basic syntax:

```bash
gcloud compute instances create INSTANCE_NAME \
  --zone=ZONE \
  --machine-type=MACHINE_TYPE
```

Example:

```bash
gcloud compute instances create web-server \
  --zone=asia-south1-a \
  --machine-type=e2-medium
```

Specify an operating system image:

```bash
gcloud compute instances create web-server \
  --zone=asia-south1-a \
  --machine-type=e2-medium \
  --image-family=debian-12 \
  --image-project=debian-cloud
```

Specify a boot disk size:

```bash
gcloud compute instances create web-server \
  --zone=asia-south1-a \
  --machine-type=e2-medium \
  --image-family=debian-12 \
  --image-project=debian-cloud \
  --boot-disk-size=20GB
```

Specify a network:

```bash
gcloud compute instances create web-server \
  --zone=asia-south1-a \
  --machine-type=e2-medium \
  --network=default
```

The selected network must exist, and the required subnet and network configuration must be available.

# 🗁 Understanding VM Machine Types

A machine type defines the virtual hardware resources assigned to a VM.

It primarily determines:

* Virtual CPU capacity.
* Memory capacity.
* Supported machine features.
* Performance characteristics.

Compute Engine provides several machine families for different workload requirements.

Common machine families include:

| Machine Family | Typical Use Case |
|---|---|
| E2 | General-purpose workloads with cost-conscious configurations |
| N2 | General-purpose enterprise workloads |
| N4 | Newer general-purpose workloads |
| C3 | Compute-intensive workloads |
| C4 | High-performance compute workloads |
| M3 | Large-memory workloads |
| Z3 | Storage-optimized workloads |

Machine availability and exact capabilities vary by region and generation.

# 🗁 Machine Type Naming

A machine type identifier often contains a family name and a size.

Examples:

```text
e2-micro
e2-small
e2-medium
n2-standard-2
n2-standard-4
c3-standard-4
```

For example:

```text
e2-medium
│  │
│  └── Machine size
└───── Machine family
```

Machine type specifications should always be checked against the current Compute Engine documentation.

# 🗁 Listing Available Machine Types

List machine types in a zone:

```bash
gcloud compute machine-types list \
  --zones=asia-south1-a
```

Inspect a machine type:

```bash
gcloud compute machine-types describe e2-medium \
  --zone=asia-south1-a
```

Filter machine types:

```bash
gcloud compute machine-types list \
  --filter="name:e2"
```

Machine type availability depends on the selected zone.

# 🗁 Understanding VM Operating System Images

A VM image contains the operating system and associated software used to initialize a virtual machine's boot disk.

Compute Engine supports multiple operating system image families.

Examples include:

* Debian.
* Ubuntu.
* Rocky Linux.
* Red Hat Enterprise Linux.
* Windows Server.
* Other supported operating systems.

An image provides the initial operating system environment for the VM.

# 🗁 Listing Available Images

List available image projects:

```bash
gcloud compute images list
```

List Debian images:

```bash
gcloud compute images list \
  --project=debian-cloud
```

Inspect an image:

```bash
gcloud compute images describe debian-12 \
  --project=debian-cloud
```

For image families, use the image family identifier supported by the image publisher.

# 🗁 Image Families

Image families simplify VM creation by allowing you to reference a family rather than a specific image version.

For example:

```bash
gcloud compute instances create app-server \
  --zone=asia-south1-a \
  --machine-type=e2-medium \
  --image-family=debian-12 \
  --image-project=debian-cloud
```

When an image family is used, Compute Engine selects the latest non-deprecated image in that family.

For reproducible deployments, consider pinning a specific image version rather than relying on a moving image family.

# 🗁 VM Storage and Boot Disks

Every Compute Engine VM requires a boot disk containing its operating system.

Additional disks can be attached for application data, databases, logs, and other workloads.

Common storage options include:

* Hyperdisk.
* Persistent Disk.
* Local SSD.

Their availability and performance characteristics depend on machine type, region, zone, and configuration.

Example boot disk configuration:

```bash
gcloud compute instances create storage-server \
  --zone=asia-south1-a \
  --machine-type=e2-medium \
  --boot-disk-type=pd-balanced \
  --boot-disk-size=30GB
```

The boot disk is created automatically when the VM is provisioned unless an existing disk is specified.

# 🗁 VM Networking

Compute Engine virtual machines connect to Google Cloud networks through virtual network interfaces.

A VM can have:

* Internal IP address.
* Optional external IP address.
* VPC network association.
* Subnetwork association.
* Firewall rule access.
* Network tags.
* Service account identity.

Example VM with an external IP:

```bash
gcloud compute instances create public-web-server \
  --zone=asia-south1-a \
  --machine-type=e2-medium \
  --network=default \
  --address=
```

An empty `--address` value is not a valid standalone request for a new external address. To use the default behavior, omit `--address`; Compute Engine normally assigns an ephemeral external IPv4 address when the selected network and configuration permit it.

Example creating a VM without an external IP:

```bash
gcloud compute instances create private-server \
  --zone=asia-south1-a \
  --machine-type=e2-medium \
  --no-address
```

A VM without an external IP can still communicate through supported private networking paths, such as Cloud NAT or VPN connectivity, when configured.

# 🗁 Connecting to a Linux VM Using SSH

SSH provides secure remote terminal access to Linux virtual machines.

Connect using Google Cloud CLI:

```bash
gcloud compute ssh web-server \
  --zone=asia-south1-a
```

Specify a username:

```bash
gcloud compute ssh developer@web-server \
  --zone=asia-south1-a
```

Run a remote command:

```bash
gcloud compute ssh web-server \
  --zone=asia-south1-a \
  --command="uname -a"
```

The CLI can manage SSH key provisioning and connection details based on the project's and instance's access configuration.

# 🗁 Connecting to a Windows VM

Windows virtual machines commonly use Remote Desktop Protocol (RDP).

A typical connection workflow is:

1. Create a Windows Server VM.
2. Configure a suitable Windows login.
3. Verify the network path.
4. Allow RDP access only from authorized sources.
5. Connect using an RDP client.

The default RDP port is:

```text
TCP 3389
```

Avoid exposing RDP broadly to the public internet. Use restricted source ranges and secure administrative access methods.

# 🗁 Managing VM Instances

Compute Engine provides commands for managing the VM lifecycle.

List instances:

```bash
gcloud compute instances list
```

Describe an instance:

```bash
gcloud compute instances describe web-server \
  --zone=asia-south1-a
```

Start an instance:

```bash
gcloud compute instances start web-server \
  --zone=asia-south1-a
```

Stop an instance:

```bash
gcloud compute instances stop web-server \
  --zone=asia-south1-a
```

Reset an instance:

```bash
gcloud compute instances reset web-server \
  --zone=asia-south1-a
```

Delete an instance:

```bash
gcloud compute instances delete web-server \
  --zone=asia-south1-a
```

Resetting an instance is similar to forcing a reboot and can interrupt running applications.

# 🗁 VM Lifecycle

A Compute Engine VM can move through different operational states.

```mermaid
stateDiagram-v2
    [*] --> Provisioning
    Provisioning --> Running
    Running --> Stopping
    Stopping --> Terminated
    Terminated --> Starting
    Starting --> Running
    Running --> Suspending
    Suspending --> Suspended
    Suspended --> Resuming
    Resuming --> Running
    Running --> Deleting
    Terminated --> Deleting
    Deleting --> Deleted
    Deleted --> [*]
```

The exact state transitions depend on the operation and VM configuration.

**Provisioning**

Google Cloud is preparing the virtual machine.

**Running**

The VM is active and its guest operating system can execute workloads.

**Stopping**

The VM is transitioning to a stopped state.

**Terminated**

The VM is stopped but its configuration and persistent disks can remain available.

**Suspended**

The VM is suspended when the selected machine type and configuration support suspension.

**Deleting**

The VM deletion operation is in progress.

# 🗁 Monitoring VM Performance

Cloud Monitoring can collect metrics from Compute Engine instances.

Common monitoring metrics include:

* CPU utilization.
* Network traffic.
* Disk throughput.
* Disk operations.
* VM availability.
* Guest operating system metrics when supported agents are configured.

Example command to inspect instance information:

```bash
gcloud compute instances describe web-server \
  --zone=asia-south1-a
```

Monitoring metrics can be viewed through:

1. Google Cloud Console.
2. Compute Engine VM details.
3. Cloud Monitoring dashboards.
4. Metrics Explorer.
5. Alerting policies.

For guest-level metrics such as memory usage and filesystem utilization, configure the appropriate Ops Agent or other supported telemetry collection method.

# 🗁 VM Metadata

Compute Engine metadata provides configuration information accessible to VM instances and their applications.

Metadata can be used for:

* Startup scripts.
* Shutdown scripts.
* Application configuration.
* Instance identification.
* Custom VM settings.

Example: Create a VM with a startup script.

```bash
gcloud compute instances create startup-demo \
  --zone=asia-south1-a \
  --machine-type=e2-medium \
  --image-family=debian-12 \
  --image-project=debian-cloud \
  --metadata-from-file=startup-script=./startup.sh
```

Example startup script:

```bash
#!/bin/bash

apt-get update
apt-get install -y nginx

systemctl enable nginx
systemctl start nginx
```

Metadata should not be treated as a secure secret store. Avoid placing passwords, private keys, or sensitive tokens in instance metadata.

# 🗁 VM Service Accounts

A Compute Engine VM can run with an attached service account.

The service account provides an identity that applications running on the VM can use to access Google Cloud services.

For example, a VM might need to read objects from a Cloud Storage bucket.

A secure configuration involves:

* Attaching an appropriate service account.
* Granting only required IAM permissions.
* Selecting suitable access scopes where applicable.
* Using supported credential discovery mechanisms.
* Avoiding downloaded service account keys.

Example:

```bash
gcloud compute instances create app-server \
  --zone=asia-south1-a \
  --machine-type=e2-medium \
  --service-account=app-runtime@ecommerce-development.iam.gserviceaccount.com \
  --scopes=https://www.googleapis.com/auth/cloud-platform
```

The service account must exist, and the necessary IAM permissions must be granted separately.

# 🗁 Compute Engine Pricing

Compute Engine pricing depends on several factors:

* Machine family and machine type.
* vCPU and memory allocation.
* Operating system licensing.
* Disk capacity and performance.
* External IP address usage.
* Network data transfer.
* GPU configuration.
* Reservations and applicable discounts.

VMs generally incur compute charges while running. Stopping a VM can stop its VM compute charges, but attached persistent disks, reserved resources, and other associated services may continue to incur costs.

Review current pricing before deploying production workloads.

[Google Cloud Compute Engine Pricing](https://cloud.google.com/compute/pricing)

# 🗁 Security Best Practices

**Use least-privilege IAM**

Grant users and service accounts only the permissions required.

**Avoid unnecessary external IP addresses**

Use private IP addresses where public connectivity is not required.

**Restrict SSH and RDP access**

Limit administrative access to trusted sources and use secure access mechanisms.

**Use OS Login**

Consider OS Login for centralized Linux SSH access and IAM-based administration.

**Keep operating systems updated**

Apply security patches and maintain supported operating system versions.

**Use service accounts carefully**

Attach dedicated workload identities rather than broad administrative identities.

**Protect sensitive information**

Do not store secrets in VM metadata or startup scripts.

**Enable monitoring and logging**

Collect operational and security telemetry.

**Use multiple zones for critical workloads**

Design workloads to tolerate individual zone failures.

**Review disk and snapshot protection**

Implement appropriate backup and recovery strategies.

# 🗁 Practical Lab: Deploy a Linux Virtual Machine

In this lab, you will create a Debian-based Compute Engine virtual machine and connect to it using SSH.

**Requirements**

* Google Cloud project.
* Google Cloud CLI installed.
* Authenticated Google Cloud account.
* Compute Engine API enabled.
* Appropriate IAM permissions.
* Billing configuration where required.

**Step 1: Select your project**

```bash
gcloud config set project hands-on-notes-dev
```

**Step 2: Enable Compute Engine API**

```bash
gcloud services enable compute.googleapis.com
```

**Step 3: Configure the default region**

```bash
gcloud config set compute/region asia-south1
```

**Step 4: Configure the default zone**

```bash
gcloud config set compute/zone asia-south1-a
```

**Step 5: Create a virtual machine**

```bash
gcloud compute instances create hands-on-vm \
  --machine-type=e2-medium \
  --image-family=debian-12 \
  --image-project=debian-cloud \
  --boot-disk-size=20GB
```

**Step 6: Verify the VM**

```bash
gcloud compute instances list
```

**Step 7: Connect through SSH**

```bash
gcloud compute ssh hands-on-vm
```

**Step 8: Inspect the operating system**

```bash
cat /etc/os-release
```

**Step 9: Check system resources**

```bash
nproc
free -h
df -h
```

**Step 10: Install Nginx**

```bash
sudo apt-get update
sudo apt-get install -y nginx
```

**Step 11: Verify Nginx**

```bash
sudo systemctl status nginx
```

**Step 12: Exit the VM**

```bash
exit
```

**Step 13: Stop the VM**

```bash
gcloud compute instances stop hands-on-vm
```

**Step 14: Delete the VM after the lab**

```bash
gcloud compute instances delete hands-on-vm
```

**Expected Result**

You should have:

* Created a Linux virtual machine.
* Connected to it using SSH.
* Inspected operating system and hardware information.
* Installed and verified Nginx.
* Practiced VM lifecycle management.

# 🗁 Troubleshooting Common Compute Engine Issues

| Problem | Possible Cause | Solution |
|---|---|---|
| VM creation fails | Compute Engine API is disabled | Enable the Compute Engine API |
| Permission denied | Missing IAM permissions | Review project-level IAM |
| Machine type unavailable | Machine type not supported in selected zone | Select a supported machine type or zone |
| Quota exceeded | Insufficient regional or resource quota | Review quotas and request an increase |
| SSH connection fails | Firewall, SSH configuration, or IAM issue | Check connectivity, OS Login, and access permissions |
| VM has no internet access | Network or external connectivity configuration | Review routes, firewall rules, and Cloud NAT |
| VM cannot access Cloud Storage | Service account lacks required permissions | Review attached service account IAM |
| Disk space exhausted | Boot or data disk capacity is insufficient | Expand the disk or add another disk |
| Application unavailable | Service, firewall, or application configuration problem | Inspect application and network logs |
| High CPU usage | Workload requires more compute capacity | Profile the application and resize or scale the workload |

# 🗁 Knowledge Check

1. What is Google Compute Engine?
2. What is a virtual machine?
3. What is the difference between a region and a zone?
4. What does a machine type determine?
5. What is the purpose of an operating system image?
6. What is the difference between a boot disk and an additional persistent disk?
7. How can you create a VM using Google Cloud CLI?
8. How do you connect to a Linux VM using SSH?
9. What is the purpose of a VM service account?
10. Why should unnecessary external IP addresses be avoided?
11. What happens to persistent disks when a VM is stopped?
12. How can you distribute workloads across multiple zones?

# 🗁 Official Documentation

* [Compute Engine Documentation](https://cloud.google.com/compute/docs)
* [Creating and Starting VM Instances](https://cloud.google.com/compute/docs/instances/create-start-instance)
* [Machine Families and Types](https://cloud.google.com/compute/docs/machine-resource)
* [Operating System Images](https://cloud.google.com/compute/docs/images)
* [Compute Engine Disks](https://cloud.google.com/compute/docs/disks)
* [Connecting to Linux VMs](https://cloud.google.com/compute/docs/connect/standard-ssh)
* [Compute Engine Networking](https://cloud.google.com/compute/docs/networking/network-overview)
* [Compute Engine Metadata](https://cloud.google.com/compute/docs/metadata/overview)
* [Compute Engine Monitoring](https://cloud.google.com/compute/docs/monitoring)
* [Compute Engine Pricing](https://cloud.google.com/compute/pricing)
