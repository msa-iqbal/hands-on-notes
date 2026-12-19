# Google Cloud VPC Firewall Rules

Google Cloud VPC firewall rules control network traffic entering and leaving virtual machine network interfaces within a Virtual Private Cloud (VPC).

They provide network-level access control by defining which traffic is allowed or denied based on direction, source, destination, protocol, port, priority, and target.

Firewall rules are an essential part of cloud network security. They help protect workloads from unauthorized access while allowing legitimate communication between application components.

Google Cloud also provides hierarchical firewall policies and network firewall policies for centralized security management across multiple projects and networks.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Understand Google Cloud VPC firewall rules.
* Differentiate ingress and egress traffic.
* Understand firewall rule direction and priority.
* Configure allow and deny rules.
* Use source and destination IP ranges.
* Configure protocol and port restrictions.
* Target firewall rules using network tags.
* Target firewall rules using service accounts.
* Understand firewall rule evaluation.
* Work with implied firewall rules.
* Manage firewall rules using Google Cloud CLI.
* Understand hierarchical firewall policies.
* Troubleshoot firewall connectivity problems.
* Apply production firewall security practices.

# 🗁 What Are VPC Firewall Rules?

VPC firewall rules are network security controls that determine whether traffic can enter or leave supported VM network interfaces.

A firewall rule specifies conditions that network traffic must satisfy.

Important configuration properties include:

| Property | Description |
|---|---|
| Name | Unique firewall rule name within the network |
| Network | VPC network associated with the rule |
| Direction | INGRESS or EGRESS |
| Priority | Determines precedence among applicable rules |
| Action | ALLOW or DENY |
| Protocol | TCP, UDP, ICMP, or other supported IP protocols |
| Ports | Destination ports for applicable protocols |
| Source ranges | Source IP ranges for ingress rules |
| Destination ranges | Destination IP ranges for egress rules |
| Target tags | VM network tags to which the rule applies |
| Target service accounts | VM service accounts to which the rule applies |
| Disabled | Controls whether the rule is enforced |

Firewall rules are stateful. When a connection is permitted, the corresponding response traffic is automatically allowed by connection tracking.

# 🗁 Firewall Architecture

A firewall rule controls traffic associated with VM network interfaces.

```mermaid
flowchart TD
    A["Network Traffic"]
    A --> B{"Traffic Direction"}
    B -->|"Ingress"| C["Ingress Firewall Evaluation"]
    B -->|"Egress"| D["Egress Firewall Evaluation"]
    C --> E{"Applicable Rules"}
    D --> F{"Applicable Rules"}
    E --> G["Allow or Deny"]
    F --> H["Allow or Deny"]
    G --> I["VM Network Interface"]
    H --> J["Destination Network"]
```

Firewall rules operate alongside routes, network policies, and other connectivity controls.

An allowed firewall rule does not guarantee connectivity if the destination service is unavailable or routing is incorrect.

# 🗁 Ingress Firewall Rules

Ingress rules control traffic entering VM network interfaces.

Common ingress use cases include:

* Allowing HTTP traffic to web servers.
* Allowing HTTPS traffic to application servers.
* Allowing SSH from trusted administrative networks.
* Allowing internal communication between application tiers.
* Allowing monitoring traffic from approved sources.

Example:

```mermaid
flowchart LR
    A["Client"]
    A --> B["Ingress Firewall"]
    B --> C["Web Server"]
    C --> D["Application"]
```

Create a rule allowing HTTP traffic:

```bash
gcloud compute firewall-rules create allow-http \
  --network=production-vpc \
  --direction=INGRESS \
  --action=ALLOW \
  --rules=tcp:80 \
  --source-ranges=0.0.0.0/0 \
  --target-tags=web-server
```

This rule allows TCP port 80 traffic from any IPv4 source to matching VM network interfaces.

# 🗁 Egress Firewall Rules

Egress rules control traffic leaving VM network interfaces.

They are useful for restricting access to external destinations and controlling communication between internal network segments.

Example:

```mermaid
flowchart LR
    A["Application VM"]
    A --> B["Egress Firewall"]
    B --> C["Destination Network"]
```

Create a rule denying traffic to a specific destination range:

```bash
gcloud compute firewall-rules create deny-restricted-egress \
  --network=production-vpc \
  --direction=EGRESS \
  --action=DENY \
  --priority=900 \
  --rules=all \
  --destination-ranges=192.0.2.0/24
```

The destination range is an example documentation range.

Egress firewall rules are useful for restricting workloads from communicating with unauthorized networks.

# 🗁 Ingress vs Egress

| Feature | Ingress | Egress |
|---|---|---|
| Direction | Entering VM interfaces | Leaving VM interfaces |
| Main purpose | Control incoming traffic | Control outgoing traffic |
| Common criteria | Source ranges | Destination ranges |
| Typical use | Web access, SSH, internal services | External access restrictions |
| Example | Allow TCP 443 | Deny access to a restricted range |

A secure network architecture should consider both directions.

# 🗁 Firewall Rule Actions

Google Cloud firewall rules support two primary actions.

**ALLOW**

Permits matching traffic.

Example:

```bash
gcloud compute firewall-rules create allow-https \
  --network=production-vpc \
  --direction=INGRESS \
  --action=ALLOW \
  --rules=tcp:443 \
  --source-ranges=0.0.0.0/0
```

**DENY**

Blocks matching traffic.

Example:

```bash
gcloud compute firewall-rules create deny-restricted-network \
  --network=production-vpc \
  --direction=INGRESS \
  --action=DENY \
  --priority=900 \
  --rules=all \
  --source-ranges=198.51.100.0/24
```

A DENY rule takes precedence over an ALLOW rule at the same priority when both are applicable.

# 🗁 Firewall Rule Priorities

Firewall rules use numerical priorities to determine which applicable rule takes precedence.

The valid priority range is 0 through 65535.

A smaller numerical value represents a higher priority.

| Priority | Meaning |
|---|---|
| 0 | Highest priority |
| 100 | Very high priority |
| 500 | High priority |
| 1000 | Common default priority |
| 5000 | Lower priority |
| 65535 | Lowest priority |

Example:

```text
Rule A:
Priority: 500
Action: DENY
Source: 198.51.100.0/24

Rule B:
Priority: 1000
Action: ALLOW
Source: 0.0.0.0/0
```

Traffic from `198.51.100.0/24` matches both rules.

Rule A has the higher priority, so the matching traffic is denied.

# 🗁 Firewall Rule Evaluation

Firewall evaluation depends on the applicable rules, their priority, and the firewall policy hierarchy.

For classic VPC firewall rules:

* Lower numerical priority takes precedence.
* At equal priority, DENY takes precedence over ALLOW.
* If multiple equally prioritized rules with the same action apply, their effects are consistent with that action.
* If no applicable user-defined rule determines the result, implied firewall rules apply.

Hierarchical firewall policies and network firewall policies introduce additional evaluation stages. Their enforcement behavior must be considered when designing enterprise network security.

# 🗁 Implied Firewall Rules

Google Cloud VPC networks have implied firewall rules.

These rules provide default traffic behavior.

The principal implied rules are:

| Rule | Direction | Action | Priority |
|---|---|---|---:|
| Implied ingress deny | Ingress | DENY | 65535 |
| Implied egress allow | Egress | ALLOW | 65535 |

The implied ingress deny blocks incoming connections unless an applicable rule allows them.

The implied egress allow permits outbound traffic unless a higher-priority applicable rule blocks it.

These are implied behaviors, not ordinary user-created firewall rules that can be modified or deleted.

# 🗁 Allowing HTTP Traffic

HTTP normally uses TCP port 80.

Create an ingress rule:

```bash
gcloud compute firewall-rules create allow-web-http \
  --network=production-vpc \
  --direction=INGRESS \
  --action=ALLOW \
  --rules=tcp:80 \
  --source-ranges=0.0.0.0/0 \
  --target-tags=web-server
```

The rule allows HTTP connections to VMs tagged `web-server`.

For production deployments, consider placing the web application behind a suitable load balancer and restricting direct VM access.

# 🗁 Allowing HTTPS Traffic

HTTPS normally uses TCP port 443.

Create an HTTPS firewall rule:

```bash
gcloud compute firewall-rules create allow-web-https \
  --network=production-vpc \
  --direction=INGRESS \
  --action=ALLOW \
  --rules=tcp:443 \
  --source-ranges=0.0.0.0/0 \
  --target-tags=web-server
```

HTTPS provides encrypted application communication through TLS.

# 🗁 Allowing SSH Access

SSH normally uses TCP port 22.

A secure approach is to restrict SSH access to trusted administrative IP ranges.

Example:

```bash
gcloud compute firewall-rules create allow-ssh-admin \
  --network=production-vpc \
  --direction=INGRESS \
  --action=ALLOW \
  --rules=tcp:22 \
  --source-ranges=203.0.113.10/32 \
  --target-tags=management-server
```

The address `203.0.113.10/32` is an example documentation address.

Avoid exposing SSH access to all IPv4 sources when a restricted administrative access path is available.

Google Cloud IAP TCP forwarding can also provide controlled administrative access without requiring a VM to expose SSH directly to the public internet.

# 🗁 Allowing Internal Communication

Applications frequently require communication between multiple network tiers.

For example:

```text
Frontend:
10.10.1.0/24

Backend:
10.10.2.0/24

Database:
10.10.3.0/24
```

Allow the frontend to communicate with the backend on TCP port 8080:

```bash
gcloud compute firewall-rules create allow-frontend-to-backend \
  --network=production-vpc \
  --direction=INGRESS \
  --action=ALLOW \
  --rules=tcp:8080 \
  --source-ranges=10.10.1.0/24 \
  --target-tags=application-server
```

Allow the backend to communicate with the database on TCP port 5432:

```bash
gcloud compute firewall-rules create allow-backend-to-database \
  --network=production-vpc \
  --direction=INGRESS \
  --action=ALLOW \
  --rules=tcp:5432 \
  --source-ranges=10.10.2.0/24 \
  --target-tags=database-server
```

This creates a controlled application communication path.

# 🗁 Protocol and Port Configuration

Firewall rules support protocol and port matching.

Common protocols include:

| Protocol | Number | Typical Use |
|---|---:|---|
| ICMP | 1 | Network diagnostics |
| TCP | 6 | HTTP, HTTPS, SSH, databases |
| UDP | 17 | DNS, DHCP, streaming |
| ESP | 50 | IPsec encapsulation |
| AH | 51 | IPsec authentication |
| SCTP | 132 | Specialized transport applications |

Example allowing TCP ports 80 and 443:

```bash
gcloud compute firewall-rules create allow-web-ports \
  --network=production-vpc \
  --direction=INGRESS \
  --action=ALLOW \
  --rules=tcp:80,tcp:443 \
  --source-ranges=0.0.0.0/0 \
  --target-tags=web-server
```

Example allowing UDP port 53:

```bash
gcloud compute firewall-rules create allow-dns-udp \
  --network=production-vpc \
  --direction=INGRESS \
  --action=ALLOW \
  --rules=udp:53 \
  --source-ranges=10.10.0.0/16 \
  --target-tags=dns-server
```

When a rule specifies a protocol without ports, it matches all ports for that protocol.

# 🗁 Source IP Ranges

Source IP ranges identify where ingress traffic originates.

Examples:

| CIDR | Meaning |
|---|---|
| `0.0.0.0/0` | All IPv4 sources |
| `10.10.0.0/16` | Internal IPv4 network |
| `192.168.1.0/24` | Private network segment |
| `203.0.113.10/32` | One example IPv4 address |

Example:

```bash
gcloud compute firewall-rules create allow-internal-ssh \
  --network=production-vpc \
  --direction=INGRESS \
  --action=ALLOW \
  --rules=tcp:22 \
  --source-ranges=10.10.0.0/16
```

This allows matching SSH traffic from the specified source range.

# 🗁 Destination IP Ranges

Destination IP ranges are commonly used with egress firewall rules.

Example:

```bash
gcloud compute firewall-rules create deny-external-network \
  --network=production-vpc \
  --direction=EGRESS \
  --action=DENY \
  --priority=900 \
  --rules=all \
  --destination-ranges=198.51.100.0/24
```

This blocks matching outbound traffic toward the specified destination range.

# 🗁 Network Tags

Network tags allow firewall rules to target selected VM network interfaces.

Example VM creation:

```bash
gcloud compute instances create web-server \
  --zone=asia-south1-a \
  --machine-type=e2-medium \
  --network=production-vpc \
  --subnet=frontend-subnet \
  --tags=web-server
```

The VM receives the `web-server` network tag.

Create a rule targeting the tag:

```bash
gcloud compute firewall-rules create allow-web-access \
  --network=production-vpc \
  --direction=INGRESS \
  --action=ALLOW \
  --rules=tcp:80,tcp:443 \
  --source-ranges=0.0.0.0/0 \
  --target-tags=web-server
```

Only matching network interfaces are targeted by the rule.

Network tags are useful for separating workloads by role.

# 🗁 Service Account-Based Targets

Firewall rules can target VM network interfaces based on the service account attached to the VM.

This provides a useful alternative to network tags.

Example:

```bash
gcloud compute firewall-rules create allow-app-service \
  --network=production-vpc \
  --direction=INGRESS \
  --action=ALLOW \
  --rules=tcp:8080 \
  --source-ranges=10.10.1.0/24 \
  --target-service-accounts=APP_SERVICE_ACCOUNT
```

Replace `APP_SERVICE_ACCOUNT` with the service account email associated with the target VM.

Service-account-based firewall targeting is useful when network access should follow workload identity rather than manually assigned tags.

# 🗁 Network Tags vs Service Accounts

| Feature | Network Tags | Service Accounts |
|---|---|---|
| Targeting method | VM network tags | Attached VM service account |
| Primary purpose | Workload grouping | Identity-based workload grouping |
| Administration | Tag management | IAM and service account management |
| Security association | Network interface metadata | VM service identity |
| Typical use | Web, application, management roles | Identity-oriented access control |

Both approaches can be used to organize firewall policies. Select the method that aligns with your network and identity governance model.

# 🗁 Creating a Firewall Rule with Multiple Sources

A rule can include multiple source ranges.

Example:

```bash
gcloud compute firewall-rules create allow-admin-networks \
  --network=production-vpc \
  --direction=INGRESS \
  --action=ALLOW \
  --rules=tcp:22 \
  --source-ranges=203.0.113.10/32,198.51.100.0/24 \
  --target-tags=management-server
```

This allows SSH traffic from either configured source range.

# 🗁 Creating a Firewall Rule with a Description

Descriptions make firewall policies easier to understand.

Example:

```bash
gcloud compute firewall-rules create allow-api-traffic \
  --network=production-vpc \
  --description="Allow API traffic from the frontend subnet" \
  --direction=INGRESS \
  --action=ALLOW \
  --rules=tcp:8080 \
  --source-ranges=10.10.1.0/24 \
  --target-tags=application-server
```

Use descriptions to document the purpose and intended scope of each rule.

# 🗁 Listing Firewall Rules

List all VPC firewall rules:

```bash
gcloud compute firewall-rules list
```

Filter rules by network:

```bash
gcloud compute firewall-rules list \
  --filter="network:production-vpc"
```

Display selected fields:

```bash
gcloud compute firewall-rules list \
  --format="table(name,network,direction,priority,allowed,denied,disabled)"
```

This helps administrators review firewall configurations.

# 🗁 Inspecting a Firewall Rule

Describe a specific firewall rule:

```bash
gcloud compute firewall-rules describe allow-web-http
```

Inspect the following properties:

* Network.
* Direction.
* Priority.
* Action.
* Source ranges.
* Destination ranges.
* Allowed protocols and ports.
* Target tags.
* Target service accounts.
* Disabled status.

# 🗁 Updating a Firewall Rule

Update the description of an existing firewall rule:

```bash
gcloud compute firewall-rules update allow-web-http \
  --description="Allow HTTP traffic to public web servers"
```

Update the priority:

```bash
gcloud compute firewall-rules update allow-web-http \
  --priority=800
```

Review the updated rule:

```bash
gcloud compute firewall-rules describe allow-web-http
```

Only supported mutable properties can be updated through this command. Some rule changes require replacing the existing rule.

# 🗁 Disabling a Firewall Rule

A firewall rule can be temporarily disabled.

Example:

```bash
gcloud compute firewall-rules update allow-web-http \
  --disabled
```

Enable it again:

```bash
gcloud compute firewall-rules update allow-web-http \
  --no-disabled
```

Disabling a rule removes its effect from firewall evaluation. Other applicable rules and implied behavior determine the resulting traffic decision.

# 🗁 Deleting a Firewall Rule

Delete an existing firewall rule:

```bash
gcloud compute firewall-rules delete allow-web-http
```

Before deletion, inspect the rule's purpose and identify any workloads that depend on it.

# 🗁 Firewall Rules and Hierarchical Policies

Google Cloud provides multiple firewall policy mechanisms.

These include:

* VPC firewall rules.
* Network firewall policies.
* Hierarchical firewall policies.

Hierarchical firewall policies can apply at the organization or folder level.

Network firewall policies provide policy management at the network level and support centralized administration of firewall rules.

These mechanisms help organizations implement consistent network security requirements across multiple projects and environments.

# 🗁 Hierarchical Firewall Policy Architecture

```mermaid
flowchart TD
    A["Organization"]
    A --> B["Hierarchical Firewall Policy"]
    B --> C["Folder A"]
    B --> D["Folder B"]
    C --> E["Project A"]
    C --> F["Project B"]
    D --> G["Project C"]
    E --> H["VPC Network"]
    F --> I["VPC Network"]
    G --> J["VPC Network"]
```

Hierarchical policies are useful for enforcing organization-wide network security standards.

# 🗁 Firewall Rule Logging

Firewall Rules Logging records information about matching connections for supported firewall rules when logging is enabled.

It can help identify:

* Allowed connections.
* Denied connections.
* Unexpected traffic.
* Firewall rule usage.
* Network access patterns.

Enable logging on a firewall rule:

```bash
gcloud compute firewall-rules update allow-web-http \
  --enable-logging
```

Disable logging:

```bash
gcloud compute firewall-rules update allow-web-http \
  --no-enable-logging
```

Inspect firewall logs in Cloud Logging.

Logging can generate additional operational costs and should be enabled according to monitoring requirements.

# 🗁 Firewall Troubleshooting

When network connectivity fails, check firewall configuration systematically.

Important checks include:

1. Verify the source and destination IP addresses.
2. Confirm the traffic direction.
3. Verify the destination protocol and port.
4. Inspect source or destination ranges.
5. Confirm the target VM's network tags or service account.
6. Review firewall priority.
7. Check disabled rules.
8. Review hierarchical and network firewall policies.
9. Inspect routes and subnet configuration.
10. Verify that the destination service is listening.
11. Inspect operating-system firewall settings.
12. Review firewall logs and Connectivity Tests results.

A firewall rule that appears correct may not apply if its target configuration does not match the VM.

# 🗁 Troubleshooting with Google Cloud CLI

List firewall rules:

```bash
gcloud compute firewall-rules list \
  --filter="network:production-vpc"
```

Inspect a specific rule:

```bash
gcloud compute firewall-rules describe allow-web-http
```

Inspect a VM:

```bash
gcloud compute instances describe web-server \
  --zone=asia-south1-a
```

Inspect network tags:

```bash
gcloud compute instances describe web-server \
  --zone=asia-south1-a \
  --format="get(tags.items)"
```

Inspect routes:

```bash
gcloud compute routes list \
  --filter="network:production-vpc"
```

For more advanced investigations, use Network Intelligence Center Connectivity Tests to evaluate supported connectivity paths and identify blocking configurations.

# 🗁 Common Firewall Problems

| Problem | Possible Cause | Solution |
|---|---|---|
| SSH connection fails | Missing TCP 22 ingress permission | Configure restricted SSH access |
| HTTP service unreachable | Missing TCP 80 rule | Create the required ingress rule |
| HTTPS connection fails | Missing TCP 443 rule | Verify HTTPS firewall configuration |
| Internal application communication fails | Incorrect source range or target | Inspect both ends of the connection |
| Firewall rule has no effect | Incorrect network tag | Verify the VM's tags |
| Service-account target fails | Incorrect attached service account | Inspect VM identity configuration |
| Traffic is unexpectedly denied | Higher-priority deny rule | Review effective firewall policies |
| Outbound access fails | Egress deny rule or missing route | Inspect egress policies and routes |
| Firewall logging is unavailable | Logging disabled or permissions missing | Enable logging and inspect Cloud Logging |
| Rule creation fails | Invalid configuration or insufficient permissions | Verify arguments and IAM permissions |

# 🗁 Production Firewall Best Practices

* Follow the principle of least privilege.
* Allow only required protocols and ports.
* Restrict ingress sources whenever possible.
* Avoid unrestricted administrative access.
* Use IAP TCP forwarding for controlled SSH access where appropriate.
* Separate workloads by application role.
* Use network tags or service-account targets consistently.
* Use explicit egress restrictions when required by security policy.
* Review firewall priority carefully.
* Avoid overlapping or redundant firewall rules.
* Use centralized firewall policies for enterprise governance.
* Enable firewall logging for important security boundaries.
* Regularly review unused and overly permissive rules.
* Document each rule's purpose.
* Automate firewall management with infrastructure-as-code.
* Test connectivity changes before production rollout.
* Review effective firewall policies rather than inspecting only individual rules.

# 🗁 Practical Lab: Configure VPC Firewall Rules

In this lab, you will create a custom VPC, configure a subnet, deploy a VM, and configure firewall rules for HTTP and SSH access.

**Requirements**

* Google Cloud project.
* Google Cloud CLI.
* Compute Engine API enabled.
* Appropriate IAM permissions.

**Step 1: Set the project**

```bash
gcloud config set project YOUR_PROJECT_ID
```

**Step 2: Enable the Compute Engine API**

```bash
gcloud services enable compute.googleapis.com
```

**Step 3: Create a custom VPC**

```bash
gcloud compute networks create firewall-lab-vpc \
  --subnet-mode=custom
```

**Step 4: Create a subnet**

```bash
gcloud compute networks subnets create firewall-lab-subnet \
  --network=firewall-lab-vpc \
  --region=asia-south1 \
  --range=10.80.1.0/24
```

**Step 5: Create a web server VM**

```bash
gcloud compute instances create firewall-lab-web \
  --zone=asia-south1-a \
  --machine-type=e2-micro \
  --network=firewall-lab-vpc \
  --subnet=firewall-lab-subnet \
  --tags=web-server \
  --image-family=debian-12 \
  --image-project=debian-cloud \
  --metadata=startup-script='#!/bin/bash
apt-get update
apt-get install -y nginx
systemctl enable nginx
systemctl start nginx'
```

**Step 6: Allow HTTP traffic**

```bash
gcloud compute firewall-rules create firewall-lab-allow-http \
  --network=firewall-lab-vpc \
  --direction=INGRESS \
  --action=ALLOW \
  --rules=tcp:80 \
  --source-ranges=0.0.0.0/0 \
  --target-tags=web-server
```

**Step 7: Allow SSH from a trusted IP**

Replace the example range with your actual administrative public IP address.

```bash
gcloud compute firewall-rules create firewall-lab-allow-ssh \
  --network=firewall-lab-vpc \
  --direction=INGRESS \
  --action=ALLOW \
  --rules=tcp:22 \
  --source-ranges=203.0.113.10/32 \
  --target-tags=web-server
```

**Step 8: Inspect firewall rules**

```bash
gcloud compute firewall-rules list \
  --filter="network:firewall-lab-vpc"
```

**Step 9: Enable firewall logging**

```bash
gcloud compute firewall-rules update firewall-lab-allow-http \
  --enable-logging
```

**Step 10: Test HTTP connectivity**

Retrieve the VM's external IP address:

```bash
gcloud compute instances describe firewall-lab-web \
  --zone=asia-south1-a \
  --format="get(networkInterfaces[0].accessConfigs[0].natIP)"
```

If the VM has an external IP address and the service is running, open the address using a browser or test it with:

```bash
curl http://VM_EXTERNAL_IP
```

**Step 11: Clean up**

Delete the VM:

```bash
gcloud compute instances delete firewall-lab-web \
  --zone=asia-south1-a
```

Delete the firewall rules:

```bash
gcloud compute firewall-rules delete firewall-lab-allow-http

gcloud compute firewall-rules delete firewall-lab-allow-ssh
```

Delete the subnet:

```bash
gcloud compute networks subnets delete firewall-lab-subnet \
  --region=asia-south1
```

Delete the VPC:

```bash
gcloud compute networks delete firewall-lab-vpc
```

**Expected Result**

You should have:

* Created a custom VPC network.
* Created a regional subnet.
* Deployed a web server VM.
* Configured HTTP access.
* Configured restricted SSH access.
* Enabled firewall logging.
* Tested network connectivity.
* Cleaned up the lab resources.

# 🗁 Knowledge Check

1. What are Google Cloud VPC firewall rules?
2. What is the difference between ingress and egress?
3. What are ALLOW and DENY actions?
4. How does firewall priority work?
5. What happens when two applicable rules have the same priority?
6. What are implied firewall rules?
7. What is the purpose of the implied ingress deny?
8. What is the purpose of the implied egress allow?
9. Which TCP port is used by HTTP?
10. Which TCP port is used by HTTPS?
11. Which TCP port is used by SSH?
12. How can firewall rules restrict traffic by source IP?
13. How can firewall rules restrict traffic by destination IP?
14. What are network tags?
15. How can service accounts be used as firewall targets?
16. What is the difference between network tags and service accounts?
17. What is Firewall Rules Logging?
18. What are hierarchical firewall policies?
19. What is the purpose of network firewall policies?
20. How can you list firewall rules using Google Cloud CLI?
21. How can you disable a firewall rule?
22. Why should unrestricted SSH access be avoided?
23. How can you troubleshoot a blocked connection?
24. Why is least-privilege firewall configuration important?
25. What firewall practices should be followed in production environments?

# 🗁 Official Documentation

* [Google Cloud VPC Firewall Rules](https://cloud.google.com/firewall/docs/firewalls)
* [VPC Firewall Rules Overview](https://cloud.google.com/vpc/docs/firewalls)
* [Firewall Rule Components](https://cloud.google.com/firewall/docs/firewalls#firewall_rule_components)
* [Firewall Rule Evaluation](https://cloud.google.com/firewall/docs/firewalls#rule_evaluation)
* [Firewall Rules Logging](https://cloud.google.com/firewall/docs/vpc-firewall-rules-logging)
* [Hierarchical Firewall Policies](https://cloud.google.com/firewall/docs/firewall-policies)
* [Network Firewall Policies](https://cloud.google.com/firewall/docs/network-firewall-policies)
* [IAP TCP Forwarding](https://cloud.google.com/iap/docs/using-tcp-forwarding)
* [Connectivity Tests](https://cloud.google.com/network-intelligence-center/docs/connectivity-tests/concepts/overview)
* [Google Cloud CLI Firewall Commands](https://cloud.google.com/sdk/gcloud/reference/compute/firewall-rules)
