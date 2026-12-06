# Google Cloud Cloud NAT

Cloud NAT (Network Address Translation) is a Google Cloud networking service that allows resources without external IP addresses to establish outbound connections to the internet and other supported external destinations.

Cloud NAT is commonly used to provide internet connectivity to private Compute Engine virtual machines while keeping them inaccessible through unsolicited inbound internet connections.

It uses Google Cloud's distributed infrastructure and integrates with Cloud Router for configuration and control-plane management.

Cloud NAT is an important component of secure cloud networking because it allows private workloads to download software updates, access external APIs, communicate with package repositories, and perform other outbound operations without requiring public IP addresses on individual virtual machines.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Understand Network Address Translation.
* Explain the purpose of Cloud NAT.
* Understand Public NAT and Private NAT.
* Understand Cloud Router integration.
* Configure Cloud NAT using Google Cloud CLI.
* Configure automatic and manual NAT IP allocation.
* Understand NAT port allocation.
* Configure NAT for selected subnet ranges.
* Monitor Cloud NAT traffic.
* Understand NAT logging.
* Troubleshoot Cloud NAT connectivity.
* Apply Cloud NAT security and production best practices.

# 🗁 What Is Network Address Translation?

Network Address Translation (NAT) is a networking technique that modifies IP address information in network packets.

It is commonly used to allow private network resources to communicate with external networks through a shared public IP address.

For example, a private virtual machine might have this internal address:

```text
10.10.2.10
```

When it connects to an external internet service, NAT can translate the source address to a public address.

```text
Private VM:
10.10.2.10

Cloud NAT:
35.201.10.20

External Server:
142.250.190.14
```

The external server sees the translated public source address rather than the VM's private address.

# 🗁 Why Cloud NAT Is Needed

Private Compute Engine instances can operate without external IP addresses.

However, applications running on those instances may still need outbound internet access.

Common use cases include:

* Downloading operating system updates.
* Installing application dependencies.
* Accessing external REST APIs.
* Communicating with software repositories.
* Retrieving container images from external registries.
* Connecting to external monitoring services.
* Sending application telemetry.
* Performing automated deployment tasks.

Without a suitable outbound connectivity mechanism, private VMs cannot directly reach arbitrary internet destinations.

Cloud NAT provides this outbound connectivity without requiring public IP addresses on individual VM interfaces.

# 🗁 Cloud NAT Architecture

Cloud NAT integrates with VPC networking and Cloud Router.

Cloud Router provides the control-plane configuration used to manage NAT.

Cloud NAT itself is implemented through Google's distributed network infrastructure rather than as a customer-managed VM or traditional NAT appliance.

```mermaid
flowchart TD
    A["Private Compute Engine VM"]
    A --> B["VPC Network"]
    B --> C["Cloud NAT"]
    C --> D["Public Internet"]
    D --> E["External API or Server"]
    E --> D
    D --> C
    C --> B
    B --> A
```

The private VM initiates the outbound connection.

Cloud NAT translates the source address and maintains the necessary connection mapping for response traffic.

# 🗁 Cloud NAT Components

Important Cloud NAT components include:

| Component | Purpose |
|---|---|
| VPC Network | Provides the networking environment |
| Subnet | Defines the private IP range |
| Cloud Router | Provides NAT configuration and control-plane integration |
| Cloud NAT Gateway | Provides network address translation |
| NAT IP Address | Public or internal address used for translation |
| NAT Port Allocation | Assigns source ports to translated connections |
| NAT Logging | Records selected NAT events |
| Monitoring | Provides traffic and resource visibility |

# 🗁 Public NAT

Public NAT allows eligible resources with private IP addresses to establish outbound connections to public internet destinations.

It is commonly used with Compute Engine VMs that do not have external IP addresses.

Example:

```mermaid
flowchart LR
    A["Private VM"]
    A --> B["Public NAT"]
    B --> C["Public Internet"]
    C --> D["External Service"]
```

Public NAT can use automatically allocated external IP addresses or manually assigned external IP addresses.

Typical use cases include:

* Software updates.
* External API communication.
* Package installation.
* External service integration.
* Outbound application traffic.

Public NAT does not make private VMs directly accessible from the public internet.

# 🗁 Private NAT

Private NAT provides address translation for communication between supported private networks.

It is useful when connecting networks that have overlapping or conflicting IP address ranges.

Example:

```mermaid
flowchart LR
    A["VPC Network A"]
    A --> B["Private NAT"]
    B --> C["VPC Network B"]
    C --> D["Private Destination"]
```

Private NAT is designed for private network connectivity scenarios rather than general public internet access.

Its supported connectivity scenarios and configuration requirements differ from Public NAT.

# 🗁 Public NAT vs Private NAT

| Feature | Public NAT | Private NAT |
|---|---|---|
| Main purpose | Outbound access to public destinations | Address translation between private networks |
| Typical destination | Public internet | Private network |
| NAT address | External IP addresses | Internal IP addresses |
| Common use | Internet connectivity for private VMs | Private network connectivity |
| Public internet access | Yes, for supported traffic | No general internet access |

Choose the NAT type according to the destination network and connectivity requirements.

# 🗁 Cloud Router

Cloud Router is a managed Google Cloud service that dynamically exchanges routes using Border Gateway Protocol (BGP).

It is commonly used with:

* Cloud VPN.
* Cloud Interconnect.
* Hybrid networking.
* Dynamic route exchange.
* Cloud NAT configuration.

For Cloud NAT, Cloud Router provides the configuration and control-plane integration.

Cloud Router does not act as a traditional VM-based router that forwards all packets through a customer-managed virtual machine.

# 🗁 Creating a VPC Network

Before configuring Cloud NAT, create or identify an existing VPC network.

Example:

```bash
gcloud compute networks create production-vpc \
  --subnet-mode=custom
```

Create a regional subnet:

```bash
gcloud compute networks subnets create private-subnet \
  --network=production-vpc \
  --region=asia-south1 \
  --range=10.10.2.0/24
```

This subnet will host private workloads.

# 🗁 Creating a Cloud Router

Create a Cloud Router:

```bash
gcloud compute routers create production-router \
  --network=production-vpc \
  --region=asia-south1
```

Inspect the router:

```bash
gcloud compute routers describe production-router \
  --region=asia-south1
```

List Cloud Routers:

```bash
gcloud compute routers list
```

The router must be associated with the VPC network and region where Cloud NAT is required.

# 🗁 Creating Cloud NAT with Automatic IP Allocation

Automatic NAT IP allocation allows Google Cloud to manage the external IP addresses used by Cloud NAT.

Create a NAT configuration:

```bash
gcloud compute routers nats create production-nat \
  --router=production-router \
  --region=asia-south1 \
  --nat-all-subnet-ip-ranges \
  --auto-allocate-nat-external-ips
```

This configuration:

* Creates a Public NAT configuration.
* Applies NAT to all subnet IP ranges in the router's region.
* Automatically allocates external NAT IP addresses.

Inspect the configuration:

```bash
gcloud compute routers nats describe production-nat \
  --router=production-router \
  --region=asia-south1
```

Automatic allocation is useful for environments where manually managing NAT addresses is unnecessary.

# 🗁 Creating Cloud NAT with Manual IP Allocation

Manual NAT IP allocation allows administrators to specify reserved external IP addresses.

It is useful when external services require predictable source IP addresses for allowlisting.

First, reserve a regional external IP address:

```bash
gcloud compute addresses create production-nat-ip \
  --region=asia-south1
```

Retrieve the address:

```bash
gcloud compute addresses describe production-nat-ip \
  --region=asia-south1
```

Create Cloud NAT using the reserved address:

```bash
gcloud compute routers nats create production-nat \
  --router=production-router \
  --region=asia-south1 \
  --nat-all-subnet-ip-ranges \
  --nat-external-ip-pool=production-nat-ip
```

The reserved address is used by Cloud NAT for eligible outbound connections.

Manual allocation is useful when maintaining a stable set of source IP addresses is important.

# 🗁 Automatic vs Manual NAT IP Allocation

| Feature | Automatic Allocation | Manual Allocation |
|---|---|---|
| IP management | Google Cloud managed | Administrator managed |
| Address selection | Automatically allocated | Explicitly reserved |
| Predictability | Depends on allocated addresses | More predictable |
| Administrative effort | Lower | Higher |
| Common use | General outbound connectivity | External IP allowlisting |

Manual allocation requires capacity planning because NAT must have sufficient addresses and ports for the workload.

# 🗁 Configuring NAT for All Subnet Ranges

Cloud NAT can cover all subnet IP ranges in the router's region.

Example:

```bash
gcloud compute routers nats create production-nat \
  --router=production-router \
  --region=asia-south1 \
  --nat-all-subnet-ip-ranges \
  --auto-allocate-nat-external-ips
```

This is convenient when all eligible subnet ranges should use the same NAT configuration.

It does not mean that every subnet in every region of the global VPC is automatically covered.

Cloud NAT configuration is regional.

# 🗁 Configuring NAT for Selected Subnets

Cloud NAT can be configured for selected subnet ranges rather than every subnet in the region.

Example:

```bash
gcloud compute routers nats create application-nat \
  --router=production-router \
  --region=asia-south1 \
  --nat-custom-subnet-ip-ranges=private-subnet \
  --auto-allocate-nat-external-ips
```

This configuration limits NAT coverage to the specified subnet.

Selected subnet ranges are useful when different workloads require different outbound connectivity policies.

# 🗁 NAT for Primary and Secondary Ranges

Cloud NAT can support primary and secondary subnet IP ranges.

This is important for workloads using alias IP addresses, including Google Kubernetes Engine.

Example:

```bash
gcloud compute routers nats create gke-nat \
  --router=production-router \
  --region=asia-south1 \
  --nat-custom-subnet-ip-ranges=private-subnet:ALL \
  --auto-allocate-nat-external-ips
```

The `ALL` selector requests NAT coverage for all applicable primary and secondary ranges of the selected subnet.

Subnet range selection should match the actual workload requirements.

# 🗁 Cloud NAT Port Allocation

Cloud NAT uses source port translation to distinguish connections that share the same translated IP address.

A NAT gateway allocates source ports to eligible network endpoints.

Important concepts include:

* NAT IP addresses.
* Source port allocation.
* Connection tracking.
* Port utilization.
* Endpoint allocation.
* Connection capacity.

A workload creating many simultaneous outbound connections may require additional NAT capacity.

Cloud NAT supports automatic port allocation and endpoint-independent mapping configurations.

The correct configuration depends on traffic patterns and application requirements.

# 🗁 Minimum and Maximum Ports per VM

Cloud NAT port allocation settings determine the number of source ports available to eligible endpoints.

For example, administrators can configure a minimum number of ports per VM:

```bash
gcloud compute routers nats update production-nat \
  --router=production-router \
  --region=asia-south1 \
  --min-ports-per-vm=128
```

A higher minimum can reduce the likelihood of port exhaustion for workloads with many simultaneous connections.

However, it can also increase NAT resource consumption.

When configuring port allocation, consider:

* Number of VMs.
* Number of simultaneous connections.
* Connection reuse behavior.
* Number of NAT IP addresses.
* Expected traffic growth.
* NAT port allocation mode.

# 🗁 Dynamic Port Allocation

Dynamic port allocation allows Cloud NAT to adjust port allocations according to endpoint demand.

It can improve utilization in environments where connection requirements vary significantly between VMs.

Example:

```bash
gcloud compute routers nats update production-nat \
  --router=production-router \
  --region=asia-south1 \
  --enable-dynamic-port-allocation
```

Dynamic allocation requires compatible NAT configuration settings.

Review the current Google Cloud documentation for supported minimum and maximum port allocation combinations before applying this configuration.

# 🗁 Cloud NAT for Private VMs

A private VM can access the internet through Cloud NAT without having an external IP address.

Create a VM without an external IP:

```bash
gcloud compute instances create private-vm \
  --zone=asia-south1-a \
  --machine-type=e2-medium \
  --network=production-vpc \
  --subnet=private-subnet \
  --no-address
```

Connect to the VM using an approved management method, such as IAP TCP forwarding or another private administrative access path.

Test outbound connectivity:

```bash
curl -I https://example.com
```

If Cloud NAT is configured correctly and outbound traffic is permitted, the VM should be able to reach the external destination.

# 🗁 Cloud NAT and Private Google Access

Cloud NAT and Private Google Access solve different connectivity problems.

Private Google Access allows eligible resources without external IP addresses to access supported Google APIs and services.

Cloud NAT allows eligible private resources to establish outbound connections to public destinations.

| Feature | Private Google Access | Cloud NAT |
|---|---|---|
| Primary purpose | Access supported Google services privately | Outbound connectivity to external destinations |
| External IP required on VM | No | No |
| Configuration | Subnet-level setting | Regional NAT configuration |
| General internet access | No | Yes |
| Typical use | Google API access | Package repositories and external APIs |

Both can be used in the same network architecture.

# 🗁 Cloud NAT and Inbound Connections

Cloud NAT is designed primarily for outbound connectivity.

It does not create a general inbound access path to private VMs.

For example:

```mermaid
flowchart TD
    A["Private VM"]
    A --> B["Cloud NAT"]
    B --> C["External API"]
    C --> B
    B --> A

    D["Unsolicited External Client"]
    D -.->|"No general inbound NAT access"| A
```

If an application must receive inbound traffic, use an appropriate architecture such as:

* External Application Load Balancer.
* Internal Application Load Balancer.
* Cloud VPN.
* Identity-Aware Proxy.
* Another supported ingress or private connectivity solution.

# 🗁 Cloud NAT Logging

Cloud NAT supports logging for selected NAT events.

Logging can help administrators investigate:

* Outbound connection failures.
* NAT port allocation problems.
* Translation activity.
* Network connectivity issues.

Cloud NAT logging can include different event categories depending on configuration and supported logging options.

Example configuration:

```bash
gcloud compute routers nats update production-nat \
  --router=production-router \
  --region=asia-south1 \
  --enable-logging \
  --log-filter=ALL
```

Supported logging filters include:

* `ALL`
* `ERRORS_ONLY`
* `TRANSLATIONS_ONLY`

For example, configure error-only logging:

```bash
gcloud compute routers nats update production-nat \
  --router=production-router \
  --region=asia-south1 \
  --enable-logging \
  --log-filter=ERRORS_ONLY
```

Logging should be configured according to troubleshooting, auditing, and operational requirements.

# 🗁 Cloud NAT Monitoring

Cloud NAT provides monitoring metrics through Cloud Monitoring.

Important monitoring areas include:

| Monitoring Area | Purpose |
|---|---|
| NAT IP utilization | Understand address consumption |
| Port allocation | Monitor available NAT ports |
| Connection count | Observe outbound connection demand |
| Dropped packets | Identify traffic failures |
| NAT configuration | Verify intended coverage |
| Error metrics | Investigate translation problems |

Monitoring is especially important for high-traffic workloads.

An application that suddenly increases its outbound connections can exhaust available NAT resources if the configuration is insufficient.

# 🗁 Cloud NAT Troubleshooting

Common Cloud NAT problems include:

* Cloud Router not configured correctly.
* NAT gateway associated with the wrong region.
* NAT gateway not covering the required subnet.
* Missing or incorrect NAT IP configuration.
* NAT port exhaustion.
* Egress firewall rules blocking outbound traffic.
* Incorrect VM subnet configuration.
* External destination unavailable.
* DNS resolution problems.
* Missing required API permissions.

Troubleshooting should begin by verifying the VM's network configuration and the NAT gateway's regional coverage.

# 🗁 Inspecting Cloud Router

List routers:

```bash
gcloud compute routers list
```

Describe a router:

```bash
gcloud compute routers describe production-router \
  --region=asia-south1
```

Inspect router configuration before changing NAT settings.

# 🗁 Inspecting Cloud NAT

List NAT configurations:

```bash
gcloud compute routers nats list \
  --router=production-router \
  --region=asia-south1
```

Describe the NAT gateway:

```bash
gcloud compute routers nats describe production-nat \
  --router=production-router \
  --region=asia-south1
```

Verify:

* NAT gateway name.
* Router association.
* Region.
* NAT IP allocation mode.
* Subnet coverage.
* Secondary range coverage.
* Port allocation settings.
* Logging configuration.

# 🗁 Troubleshooting NAT Port Exhaustion

NAT port exhaustion can occur when workloads create more simultaneous outbound connections than the available translated source ports can support.

Possible symptoms include:

* Intermittent outbound connection failures.
* Connection timeouts.
* NAT allocation errors.
* Application API failures.

Possible solutions:

* Increase the number of NAT IP addresses.
* Review minimum port allocation.
* Enable dynamic port allocation where appropriate.
* Reduce unnecessary short-lived connections.
* Reuse HTTP connections.
* Review application connection pooling.
* Monitor NAT allocation metrics.

Do not assume that increasing the number of VM instances automatically solves NAT capacity problems.

# 🗁 Cloud NAT Best Practices

* Use private IP addresses for workloads that do not require direct inbound internet access.
* Configure Cloud NAT for the required regions.
* Select only the subnet ranges that need NAT.
* Use manual NAT IP allocation when predictable source addresses are required.
* Monitor NAT IP and port utilization.
* Enable NAT logging for relevant troubleshooting and auditing.
* Configure port allocation according to expected connection demand.
* Use dynamic port allocation where it fits the workload.
* Review egress firewall policies.
* Use Private Google Access for supported Google API access.
* Avoid exposing private workloads through unnecessary external IP addresses.
* Use connection pooling for applications that generate large numbers of outbound connections.
* Plan NAT capacity for traffic growth.
* Document NAT IP addresses and associated external allowlists.
* Use infrastructure-as-code for repeatable NAT deployments.
* Regularly review Cloud Monitoring metrics and NAT configuration.

# 🗁 Practical Lab: Configure Cloud NAT

In this lab, you will create a custom VPC, deploy a private VM, configure Cloud Router and Cloud NAT, and test outbound internet connectivity.

**Requirements**

* Google Cloud project.
* Google Cloud CLI.
* Compute Engine API enabled.
* Appropriate IAM permissions.
* Billing enabled for resources requiring billable services.

**Step 1: Select the project**

```bash
gcloud config set project YOUR_PROJECT_ID
```

**Step 2: Enable Compute Engine API**

```bash
gcloud services enable compute.googleapis.com
```

**Step 3: Create a custom VPC**

```bash
gcloud compute networks create nat-lab-vpc \
  --subnet-mode=custom
```

**Step 4: Create a private subnet**

```bash
gcloud compute networks subnets create nat-lab-subnet \
  --network=nat-lab-vpc \
  --region=asia-south1 \
  --range=10.90.1.0/24
```

**Step 5: Create a Cloud Router**

```bash
gcloud compute routers create nat-lab-router \
  --network=nat-lab-vpc \
  --region=asia-south1
```

**Step 6: Create Cloud NAT**

```bash
gcloud compute routers nats create nat-lab-gateway \
  --router=nat-lab-router \
  --region=asia-south1 \
  --nat-all-subnet-ip-ranges \
  --auto-allocate-nat-external-ips
```

**Step 7: Create a private VM**

```bash
gcloud compute instances create nat-lab-vm \
  --zone=asia-south1-a \
  --machine-type=e2-micro \
  --network=nat-lab-vpc \
  --subnet=nat-lab-subnet \
  --no-address \
  --image-family=debian-12 \
  --image-project=debian-cloud
```

The `--no-address` option prevents assignment of an external IPv4 address to the VM.

**Step 8: Inspect the VM**

```bash
gcloud compute instances describe nat-lab-vm \
  --zone=asia-south1-a
```

**Step 9: Connect to the private VM**

If IAP TCP forwarding is configured and authorized, connect using:

```bash
gcloud compute ssh nat-lab-vm \
  --zone=asia-south1-a \
  --tunnel-through-iap
```

This requires an appropriate IAP firewall rule and IAM permissions. IAP connectivity is separate from Cloud NAT.

**Step 10: Test outbound connectivity**

From the VM:

```bash
curl -I https://example.com
```

Test DNS resolution:

```bash
getent hosts example.com
```

A successful response demonstrates outbound connectivity when the destination and DNS services are reachable.

**Step 11: Inspect NAT configuration**

```bash
gcloud compute routers nats describe nat-lab-gateway \
  --router=nat-lab-router \
  --region=asia-south1
```

**Step 12: Inspect NAT logs and metrics**

Use Cloud Logging and Cloud Monitoring to review available NAT events and metrics.

**Step 13: Clean up the lab**

Delete the VM:

```bash
gcloud compute instances delete nat-lab-vm \
  --zone=asia-south1-a
```

Delete the Cloud NAT configuration:

```bash
gcloud compute routers nats delete nat-lab-gateway \
  --router=nat-lab-router \
  --region=asia-south1
```

Delete the Cloud Router:

```bash
gcloud compute routers delete nat-lab-router \
  --region=asia-south1
```

Delete the subnet:

```bash
gcloud compute networks subnets delete nat-lab-subnet \
  --region=asia-south1
```

Delete the VPC:

```bash
gcloud compute networks delete nat-lab-vpc
```

**Expected Result**

You should have:

* Created a custom VPC.
* Created a private subnet.
* Created a Cloud Router.
* Configured Cloud NAT.
* Deployed a VM without an external IP address.
* Tested outbound connectivity.
* Inspected NAT configuration.
* Cleaned up the lab resources.

# 🗁 Knowledge Check

1. What is Network Address Translation?
2. What is Google Cloud Cloud NAT?
3. Why is Cloud NAT useful for private VMs?
4. What is the difference between Public NAT and Private NAT?
5. What is the role of Cloud Router in Cloud NAT?
6. Does Cloud Router forward packets like a customer-managed router VM?
7. Can a VM without an external IP address access the internet through Cloud NAT?
8. What is automatic NAT IP allocation?
9. What is manual NAT IP allocation?
10. Why might an organization need a static NAT IP address?
11. Can one Cloud NAT configuration cover every subnet in every VPC region?
12. What is the purpose of NAT port allocation?
13. What is dynamic port allocation?
14. What is NAT port exhaustion?
15. How does Cloud NAT differ from Private Google Access?
16. Does Cloud NAT provide general inbound internet access?
17. What are common uses of Cloud NAT?
18. What information can Cloud NAT logging provide?
19. Which metrics should be monitored for Cloud NAT?
20. How can NAT port exhaustion be addressed?
21. How do you inspect Cloud NAT configuration using `gcloud`?
22. Why should NAT be configured regionally?
23. How can egress firewall rules affect NAT connectivity?
24. Why is connection pooling useful for high-traffic applications?
25. Which Cloud NAT practices are important in production?

# 🗁 Official Documentation

* [Cloud NAT Overview](https://cloud.google.com/nat/docs/overview)
* [Cloud NAT Concepts](https://cloud.google.com/nat/docs/concepts/overview)
* [Public NAT](https://cloud.google.com/nat/docs/public-nat)
* [Private NAT](https://cloud.google.com/nat/docs/private-nat)
* [Configure Public NAT](https://cloud.google.com/nat/docs/set-up-public-nat)
* [NAT IP Addresses](https://cloud.google.com/nat/docs/public-nat#nat_ip_addresses)
* [NAT Port Allocation](https://cloud.google.com/nat/docs/ports-and-addresses)
* [Cloud NAT Logging](https://cloud.google.com/nat/docs/logging)
* [Cloud NAT Monitoring](https://cloud.google.com/nat/docs/monitoring)
* [Cloud Router Overview](https://cloud.google.com/network-connectivity/docs/router/concepts/overview)
* [Google Cloud CLI Cloud NAT Commands](https://cloud.google.com/sdk/gcloud/reference/compute/routers/nats)
