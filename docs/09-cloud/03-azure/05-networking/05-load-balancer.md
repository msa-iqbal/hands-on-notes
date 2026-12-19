# Azure Load Balancer

Azure Load Balancer is a Layer 4 load-balancing service that distributes incoming network traffic across multiple backend resources.

It operates at the transport layer and supports TCP and UDP traffic.

Azure Load Balancer improves application availability, scalability, and reliability by distributing connections across healthy backend instances.

Common use cases include:

* Distributing traffic across multiple virtual machines.
* Building highly available application architectures.
* Scaling network-based applications.
* Providing inbound connectivity to private workloads.
* Supporting outbound connectivity scenarios.
* Implementing internal application load balancing.
* Distributing traffic across virtual machine scale sets.

# 🗁 What Is Azure Load Balancer?

Azure Load Balancer is a managed networking service that distributes network flows across backend resources according to configured load-balancing rules and health probes.

It uses a frontend IP address to receive or provide network connectivity and a backend pool containing the resources that participate in load balancing.

A typical load-balancing configuration includes:

* Frontend IP configuration.
* Backend address pool.
* Health probe.
* Load-balancing rule.
* Optional inbound NAT rules.
* Optional outbound rules.

```mermaid
flowchart TD
    Client["Client"]
    Frontend["Load Balancer Frontend IP"]
    LB["Azure Load Balancer"]
    Probe["Health Probe"]
    VM1["Backend VM 1"]
    VM2["Backend VM 2"]
    VM3["Backend VM 3"]

    Client --> Frontend
    Frontend --> LB
    LB --> VM1
    LB --> VM2
    LB --> VM3
    Probe -.-> VM1
    Probe -.-> VM2
    Probe -.-> VM3
```

# 🗁 Why Load Balancing Is Important

A single application server can become a bottleneck or a single point of failure.

Load balancing distributes network traffic across multiple backend instances.

**High Availability**

If a backend instance becomes unhealthy, the load balancer stops directing new flows to that instance.

**Scalability**

Additional backend instances can be added to handle increased demand.

**Traffic Distribution**

Connections are distributed across backend resources according to the configured distribution mode.

**Fault Tolerance**

The application can continue serving traffic when individual backend instances become unavailable, provided healthy instances remain.

**Network Connectivity**

Internal and public load balancers provide different connectivity models for private and internet-facing workloads.

# 🗁 Types of Azure Load Balancer

Azure Load Balancer provides two primary deployment types.

| Type | Description | Typical use |
|---|---|---|
| Public Load Balancer | Uses a public frontend IP address | Internet-facing applications |
| Internal Load Balancer | Uses a private frontend IP address | Internal applications and services |

Both types operate at Layer 4 and support TCP and UDP.

# 🗁 Public Load Balancer

A Public Load Balancer provides a public frontend IP address.

Clients on the internet can connect to the public frontend, and the load balancer distributes eligible traffic to backend resources.

Example architecture:

```mermaid
flowchart TD
    Internet["Internet Clients"]
    PublicIP["Public Frontend IP"]
    LB["Public Load Balancer"]
    Web1["Web VM 1"]
    Web2["Web VM 2"]
    Web3["Web VM 3"]

    Internet --> PublicIP
    PublicIP --> LB
    LB --> Web1
    LB --> Web2
    LB --> Web3
```

Common use cases:

* Public web applications.
* Internet-facing APIs.
* Public TCP services.
* Public UDP services.

A Public Load Balancer does not inspect HTTP paths, headers, cookies, or TLS application content.

# 🗁 Internal Load Balancer

An Internal Load Balancer uses a private frontend IP address from a virtual network subnet.

It distributes traffic between backend resources without exposing its frontend directly to the public internet.

Example:

```mermaid
flowchart TD
    Web["Web Application Tier"]
    ILB["Internal Load Balancer"]
    API1["API VM 1"]
    API2["API VM 2"]
    API3["API VM 3"]
    DB["Database Tier"]

    Web --> ILB
    ILB --> API1
    ILB --> API2
    ILB --> API3
    API1 --> DB
    API2 --> DB
    API3 --> DB
```

Common use cases:

* Internal APIs.
* Application service tiers.
* Database access endpoints.
* Private enterprise applications.
* Backend services in hub-and-spoke architectures.

# 🗁 Azure Load Balancer SKUs

Azure Load Balancer offers different SKU options.

| Feature | Basic | Standard |
|---|---|---|
| Availability zones | Not supported | Supported where available |
| Backend pool | Basic capabilities | Advanced capabilities |
| Health probes | Basic capabilities | Advanced capabilities |
| Outbound rules | Not supported | Supported |
| SLA | No availability SLA | Zone-dependent availability SLA |
| Security | Less granular configuration | Secure by default |
| Recommendation | Legacy workloads | New deployments |

The Basic Load Balancer was retired on September 30, 2025. Standard Load Balancer is the appropriate choice for new deployments.

# 🗁 Frontend IP Configuration

The frontend IP configuration defines the IP address through which clients access the load balancer.

A load balancer can have multiple frontend IP configurations.

Frontend IP configurations can use:

* Public IP addresses.
* Private IP addresses.

Public frontend example:

```text
Load Balancer: lb-public-web
Frontend Name: frontend-public
IP Type: Public
Public IP: pip-web
```

Internal frontend example:

```text
Load Balancer: lb-internal-api
Frontend Name: frontend-private
IP Type: Private
Private IP: 10.110.2.10
```

The selected frontend determines the connectivity model.

# 🗁 Backend Address Pool

A backend pool contains the resources that receive traffic from the load balancer.

Backend resources can include supported network interfaces, virtual machines, and virtual machine scale sets.

Example:

```text
Backend Pool: pool-web

VM 1: vm-web-01
VM 2: vm-web-02
VM 3: vm-web-03
```

```mermaid
flowchart TD
    LB["Azure Load Balancer"]
    Pool["Backend Pool"]
    VM1["VM Web 01"]
    VM2["VM Web 02"]
    VM3["VM Web 03"]

    LB --> Pool
    Pool --> VM1
    Pool --> VM2
    Pool --> VM3
```

The load balancer uses the backend pool when processing matching traffic.

# 🗁 Health Probes

A health probe monitors backend instance availability.

The load balancer uses probe results to determine whether a backend instance should receive new traffic.

Supported probe protocols include:

* TCP.
* HTTP.
* HTTPS.

Example:

```text
Probe Name: probe-web
Protocol: HTTP
Port: 80
Path: /health
Interval: 5 seconds
Probe Threshold: 2
```

An HTTP health probe requests the configured path from the backend instance.

A successful response indicates that the backend is healthy according to the probe configuration.

```mermaid
flowchart TD
    Start["Health Probe"]
    VM1["Backend VM 1"]
    VM2["Backend VM 2"]
    VM3["Backend VM 3"]
    Healthy["Healthy Backend"]
    Unhealthy["Unhealthy Backend"]

    Start --> VM1
    Start --> VM2
    Start --> VM3

    VM1 --> Healthy
    VM2 --> Unhealthy
    VM3 --> Healthy
```

When a backend becomes unhealthy, the load balancer stops assigning new flows to it.

Existing connections and recovery behavior depend on the protocol, connection state, probe configuration, and load-balancing settings.

# 🗁 Load-Balancing Rules

A load-balancing rule defines how traffic arriving at a frontend IP address is distributed to the backend pool.

A rule includes:

* Frontend IP configuration.
* Backend pool.
* Protocol.
* Frontend port.
* Backend port.
* Health probe.
* Session persistence mode.
* Idle timeout.
* Floating IP configuration when required.

Example:

| Property | Value |
|---|---|
| Name | `rule-https` |
| Protocol | TCP |
| Frontend Port | 443 |
| Backend Port | 443 |
| Backend Pool | `pool-web` |
| Health Probe | `probe-https` |

This rule distributes eligible TCP traffic received on frontend port `443` to backend port `443`.

# 🗁 Load Distribution Modes

Azure Load Balancer supports different session distribution modes.

**Default: Five-Tuple Hash**

The default distribution uses a hash based on:

* Source IP address.
* Source port.
* Destination IP address.
* Destination port.
* Protocol.

This distributes network flows across backend instances.

**Source IP Affinity: Two-Tuple Hash**

Uses:

* Source IP address.
* Destination IP address.

Connections from the same source and destination address combination are directed consistently according to the hash.

**Source IP and Protocol Affinity: Three-Tuple Hash**

Uses:

* Source IP address.
* Destination IP address.
* Protocol.

These affinity modes are useful for workloads that require a degree of client-to-backend persistence.

Load Balancer does not provide application-layer session persistence. Application sessions should be designed appropriately, commonly using shared session storage or stateless application architecture.

# 🗁 Inbound NAT Rules

Inbound Network Address Translation (NAT) rules map traffic received on a frontend IP address and port to a specific backend instance and port.

They are useful for direct access to individual backend virtual machines.

Example:

```text
Frontend IP: 20.30.40.50
Frontend Port: 50001
Backend VM: vm-web-01
Backend Port: 22
Protocol: TCP
```

A connection to the frontend port is translated to the SSH port of the specified backend VM.

Inbound NAT rules are different from load-balancing rules:

| Feature | Load-Balancing Rule | Inbound NAT Rule |
|---|---|---|
| Destination | Backend pool | Specific backend instance |
| Purpose | Distribute traffic | Direct traffic to one instance |
| Common use | Application traffic | Administrative access |
| Health probe | Typically required | Not used for backend selection |

# 🗁 Outbound Rules

Outbound rules define how backend pool instances establish outbound internet connectivity through a public Load Balancer.

They provide explicit control over outbound connectivity and source network address translation (SNAT).

An outbound rule can specify:

* Frontend public IP configuration.
* Backend pool.
* Protocol.
* Idle timeout.
* TCP reset behavior.
* Allocated outbound ports.

Example:

```text
Outbound Rule: rule-outbound
Frontend: frontend-public
Backend Pool: pool-web
Protocol: All
Idle Timeout: 15 minutes
```

Outbound connectivity should be planned explicitly for new architectures. Azure NAT Gateway is another common option for providing scalable outbound internet connectivity.

# 🗁 Floating IP

Floating IP is an advanced load-balancing configuration used by certain network architectures.

It enables direct server return and supports scenarios that require the backend instance to use the frontend IP as part of its network configuration.

Common scenarios include:

* SQL Server Always On Availability Groups.
* Network virtual appliances.
* High-availability network architectures.
* Applications requiring direct server return.

Floating IP must be configured together with the required backend operating-system and network settings.

# 🗁 Azure Load Balancer Architecture

A typical highly available web application architecture contains:

* Public Load Balancer.
* Frontend public IP.
* Backend pool.
* Multiple web servers.
* Health probes.
* Load-balancing rules.

```mermaid
flowchart TD
    Internet["Internet"]
    PublicIP["Public IP"]
    LB["Public Load Balancer"]
    Probe["HTTP Health Probe"]
    Pool["Backend Pool"]
    VM1["Web VM 1"]
    VM2["Web VM 2"]
    VM3["Web VM 3"]
    Database["Database Service"]

    Internet --> PublicIP
    PublicIP --> LB
    LB --> Pool

    Pool --> VM1
    Pool --> VM2
    Pool --> VM3

    Probe -.-> VM1
    Probe -.-> VM2
    Probe -.-> VM3

    VM1 --> Database
    VM2 --> Database
    VM3 --> Database
```

# 🗁 Creating a Load Balancer Using Azure Portal

To create a Load Balancer:

1. Sign in to the Azure Portal.
2. Search for **Load Balancers**.
3. Select **Create**.
4. Choose the subscription.
5. Select the resource group.
6. Enter the load balancer name.
7. Choose the region.
8. Select the Standard SKU.
9. Choose Public or Internal.
10. Configure the frontend IP.
11. Configure the backend pool.
12. Configure health probes.
13. Create load-balancing rules.
14. Review and create the resource.

Example configuration:

| Setting | Value |
|---|---|
| Name | `lb-web` |
| SKU | Standard |
| Type | Public |
| Resource Group | `rg-load-balancing` |
| Region | `East US` |

# 🗁 Creating a Load Balancer Using Azure CLI

Azure CLI provides commands to create and manage Azure Load Balancers.

**Step 1: Sign in**

```bash
az login
```

**Step 2: Create a resource group**

```bash
az group create \
  --name rg-lb-lab \
  --location eastus
```

**Step 3: Create a virtual network**

```bash
az network vnet create \
  --resource-group rg-lb-lab \
  --name vnet-lb \
  --location eastus \
  --address-prefixes 10.110.0.0/16 \
  --subnet-name snet-web \
  --subnet-prefixes 10.110.1.0/24
```

# 🗁 Creating a Public IP Address

A Public Load Balancer requires a public frontend IP configuration.

```bash
az network public-ip create \
  --resource-group rg-lb-lab \
  --name pip-lb \
  --location eastus \
  --sku Standard \
  --allocation-method Static
```

# 🗁 Creating a Public Load Balancer

Create a Standard Public Load Balancer:

```bash
az network lb create \
  --resource-group rg-lb-lab \
  --name lb-web \
  --location eastus \
  --sku Standard \
  --public-ip-address pip-lb \
  --frontend-ip-name frontend-public \
  --backend-pool-name pool-web
```

# 🗁 Creating a Health Probe

Create an HTTP health probe:

```bash
az network lb probe create \
  --resource-group rg-lb-lab \
  --lb-name lb-web \
  --name probe-web \
  --protocol Http \
  --port 80 \
  --path /health
```

The backend application must expose the configured health endpoint and return an appropriate successful response.

# 🗁 Creating a Load-Balancing Rule

Create a rule that distributes HTTP traffic:

```bash
az network lb rule create \
  --resource-group rg-lb-lab \
  --lb-name lb-web \
  --name rule-http \
  --protocol Tcp \
  --frontend-ip-name frontend-public \
  --frontend-port 80 \
  --backend-pool-name pool-web \
  --backend-port 80 \
  --probe-name probe-web
```

The rule distributes eligible traffic received on frontend TCP port `80` to the backend pool on port `80`.

# 🗁 Creating Backend Virtual Machines

Create a virtual machine:

```bash
az vm create \
  --resource-group rg-lb-lab \
  --name vm-web-01 \
  --location eastus \
  --image Ubuntu2204 \
  --vnet-name vnet-lb \
  --subnet snet-web \
  --admin-username azureuser \
  --generate-ssh-keys
```

Create another backend instance:

```bash
az vm create \
  --resource-group rg-lb-lab \
  --name vm-web-02 \
  --location eastus \
  --image Ubuntu2204 \
  --vnet-name vnet-lb \
  --subnet snet-web \
  --admin-username azureuser \
  --generate-ssh-keys
```

These commands create virtual machines with network interfaces in the specified subnet.

For a complete deployment, configure the web application and health endpoint on both machines.

# 🗁 Adding Network Interfaces to the Backend Pool

Get the network interface IDs:

```bash
NIC1=$(az vm show \
  --resource-group rg-lb-lab \
  --name vm-web-01 \
  --query networkProfile.networkInterfaces[0].id \
  --output tsv)

NIC2=$(az vm show \
  --resource-group rg-lb-lab \
  --name vm-web-02 \
  --query networkProfile.networkInterfaces[0].id \
  --output tsv)
```

Add the first network interface:

```bash
az network nic ip-config address-pool add \
  --resource-group rg-lb-lab \
  --nic-name "$(basename "$NIC1")" \
  --ip-config-name ipconfig1 \
  --lb-name lb-web \
  --address-pool pool-web
```

Add the second network interface:

```bash
az network nic ip-config address-pool add \
  --resource-group rg-lb-lab \
  --nic-name "$(basename "$NIC2")" \
  --ip-config-name ipconfig1 \
  --lb-name lb-web \
  --address-pool pool-web
```

The example assumes the network interfaces use the default IP configuration name `ipconfig1`.

# 🗁 Verifying the Load Balancer

Inspect the Load Balancer:

```bash
az network lb show \
  --resource-group rg-lb-lab \
  --name lb-web \
  --output json
```

List frontend IP configurations:

```bash
az network lb frontend-ip list \
  --resource-group rg-lb-lab \
  --lb-name lb-web \
  --output table
```

List backend pools:

```bash
az network lb address-pool list \
  --resource-group rg-lb-lab \
  --lb-name lb-web \
  --output table
```

List health probes:

```bash
az network lb probe list \
  --resource-group rg-lb-lab \
  --lb-name lb-web \
  --output table
```

List load-balancing rules:

```bash
az network lb rule list \
  --resource-group rg-lb-lab \
  --lb-name lb-web \
  --output table
```

# 🗁 Creating an Internal Load Balancer

An Internal Load Balancer uses a private frontend IP address.

Create an internal Load Balancer:

```bash
az network lb create \
  --resource-group rg-lb-lab \
  --name lb-internal-api \
  --location eastus \
  --sku Standard \
  --vnet-name vnet-lb \
  --subnet snet-web \
  --frontend-ip-name frontend-private \
  --private-ip-address 10.110.1.10 \
  --backend-pool-name pool-api
```

The private frontend address must belong to the selected subnet's address space and must not already be assigned.

An internal load balancer can be accessed by clients that have network connectivity to its private frontend.

# 🗁 Load Balancer and Availability Zones

Standard Load Balancer supports availability-zone configurations in supported Azure regions.

Depending on the frontend configuration, it can use:

* Zone-redundant frontend IP configurations.
* Zonal frontend IP configurations.
* Regional configurations where applicable.

Zone-redundant frontends can improve resilience against a single availability-zone failure.

Backend resources must also be deployed across suitable availability zones to achieve meaningful workload-level resilience.

# 🗁 Load Balancer and Virtual Machine Scale Sets

Azure Load Balancer can distribute traffic across instances in a Virtual Machine Scale Set.

A scale set allows administrators to manage multiple virtual machines as a group.

```mermaid
flowchart TD
    Client["Clients"]
    LB["Azure Load Balancer"]
    VMSS["Virtual Machine Scale Set"]
    VM1["Instance 1"]
    VM2["Instance 2"]
    VM3["Instance 3"]
    VM4["Instance 4"]

    Client --> LB
    LB --> VMSS
    VMSS --> VM1
    VMSS --> VM2
    VMSS --> VM3
    VMSS --> VM4
```

This architecture supports horizontally scaled application deployments.

# 🗁 Azure Load Balancer vs Application Gateway

Azure Load Balancer and Application Gateway solve different networking problems.

| Feature | Azure Load Balancer | Application Gateway |
|---|---|---|
| OSI layer | Layer 4 | Layer 7 |
| Protocols | TCP and UDP | HTTP and HTTPS |
| Routing | Network-flow distribution | HTTP request routing |
| URL-based routing | No | Yes |
| Host-based routing | No | Yes |
| TLS termination | No | Yes |
| Web Application Firewall | No | Supported WAF capability |
| Common use | TCP/UDP workloads | Web applications |

Use Azure Load Balancer when transport-layer traffic distribution is required.

Use Application Gateway when HTTP-aware routing and web application delivery features are required.

# 🗁 Azure Load Balancer vs Traffic Manager

Azure Load Balancer distributes traffic within a regional networking architecture.

Azure Traffic Manager is a DNS-based traffic distribution service that directs clients to application endpoints based on routing policies.

| Feature | Azure Load Balancer | Azure Traffic Manager |
|---|---|---|
| Operating model | Network traffic distribution | DNS-based endpoint selection |
| Primary layer | Layer 4 | DNS |
| Scope | Regional network architecture | Global endpoint routing |
| Health monitoring | Backend health probes | Endpoint monitoring |
| Typical use | Distribute traffic across VMs | Direct clients across regions |

These services can be combined in multi-region application architectures.

# 🗁 Troubleshooting Azure Load Balancer

| Problem | Possible cause | Investigation |
|---|---|---|
| Application is unreachable | Incorrect frontend configuration | Inspect frontend IP |
| Traffic reaches no backend | Empty backend pool | Verify backend membership |
| Backend is unhealthy | Health probe failure | Check probe protocol, port, and path |
| Only one backend receives traffic | Other backends are unhealthy or flow distribution behavior | Inspect probe and backend status |
| HTTP connection fails | Missing load-balancing rule | Inspect frontend and backend ports |
| Internal service is inaccessible | Incorrect private frontend or network path | Verify subnet and routing |
| Outbound connectivity fails | Missing outbound configuration | Review outbound rules and NAT |
| New backend does not receive traffic | NIC not associated with backend pool | Inspect backend membership |
| Application Gateway works but LB does not | Different routing or security configuration | Compare listeners, probes, and NSGs |

A practical troubleshooting workflow:

```mermaid
flowchart TD
    Start["Load Balancer Connectivity Issue"]
    Frontend["Verify Frontend IP"]
    Backend["Verify Backend Pool"]
    Probe["Check Health Probes"]
    Rules["Review Load-Balancing Rules"]
    NSG["Check NSGs"]
    Route["Check Effective Routes"]
    Service["Verify Backend Application"]
    Result["Test Client Connectivity"]

    Start --> Frontend
    Frontend --> Backend
    Backend --> Probe
    Probe --> Rules
    Rules --> NSG
    NSG --> Route
    Route --> Service
    Service --> Result
```

# 🗁 Best Practices

Recommended Azure Load Balancer practices:

* Use Standard Load Balancer for new deployments.
* Deploy multiple backend instances.
* Configure meaningful health probes.
* Ensure health endpoints accurately reflect application availability.
* Use separate public and internal load balancers when appropriate.
* Distribute backend resources across availability zones when supported.
* Use NSGs to control frontend and backend traffic.
* Plan outbound connectivity explicitly.
* Monitor backend health and connection behavior.
* Avoid relying on application session state stored only on one backend.
* Configure appropriate idle timeouts.
* Use Application Gateway for HTTP-aware routing requirements.
* Use Traffic Manager or other global traffic management services for multi-region endpoint selection.
* Document frontend, backend, probe, and rule dependencies.
* Test failure scenarios before production deployment.

# 🗁 Practical Lab

**Objective:** Build a basic Standard Public Load Balancer with a frontend IP, backend pool, health probe, and HTTP load-balancing rule.

**Step 1: Create a resource group**

```bash
az group create \
  --name rg-lb-practice \
  --location eastus
```

**Step 2: Create a virtual network**

```bash
az network vnet create \
  --resource-group rg-lb-practice \
  --name vnet-practice \
  --location eastus \
  --address-prefixes 10.120.0.0/16 \
  --subnet-name snet-web \
  --subnet-prefixes 10.120.1.0/24
```

**Step 3: Create a Standard public IP**

```bash
az network public-ip create \
  --resource-group rg-lb-practice \
  --name pip-practice \
  --location eastus \
  --sku Standard \
  --allocation-method Static
```

**Step 4: Create a Standard Load Balancer**

```bash
az network lb create \
  --resource-group rg-lb-practice \
  --name lb-practice \
  --location eastus \
  --sku Standard \
  --public-ip-address pip-practice \
  --frontend-ip-name frontend-public \
  --backend-pool-name pool-web
```

**Step 5: Create a health probe**

```bash
az network lb probe create \
  --resource-group rg-lb-practice \
  --lb-name lb-practice \
  --name probe-http \
  --protocol Http \
  --port 80 \
  --path /health
```

**Step 6: Create an HTTP load-balancing rule**

```bash
az network lb rule create \
  --resource-group rg-lb-practice \
  --lb-name lb-practice \
  --name rule-http \
  --protocol Tcp \
  --frontend-ip-name frontend-public \
  --frontend-port 80 \
  --backend-pool-name pool-web \
  --backend-port 80 \
  --probe-name probe-http
```

**Step 7: Inspect the backend pool**

```bash
az network lb address-pool list \
  --resource-group rg-lb-practice \
  --lb-name lb-practice \
  --output table
```

**Step 8: Inspect the health probe**

```bash
az network lb probe list \
  --resource-group rg-lb-practice \
  --lb-name lb-practice \
  --output table
```

**Step 9: Inspect the load-balancing rule**

```bash
az network lb rule list \
  --resource-group rg-lb-practice \
  --lb-name lb-practice \
  --output table
```

**Step 10: Clean up**

```bash
az group delete \
  --name rg-lb-practice \
  --yes \
  --no-wait
```

# 🗁 Knowledge Check

1. What is Azure Load Balancer?
2. Which OSI layer does Azure Load Balancer operate at?
3. What is the difference between a Public and Internal Load Balancer?
4. What are the main components of a load balancer?
5. What is a frontend IP configuration?
6. What is a backend address pool?
7. What is the purpose of a health probe?
8. Which protocols can health probes use?
9. What is a load-balancing rule?
10. What is the difference between five-tuple and source IP affinity?
11. What is an inbound NAT rule?
12. How are inbound NAT rules different from load-balancing rules?
13. What is the purpose of an outbound rule?
14. What is Floating IP?
15. How does Standard Load Balancer support availability zones?
16. How can Load Balancer work with Virtual Machine Scale Sets?
17. What is the difference between Load Balancer and Application Gateway?
18. What is the difference between Load Balancer and Traffic Manager?
19. Why are health probes important?
20. How would you troubleshoot an unhealthy backend instance?

# 🗁 Official Documentation

* [Azure Load Balancer Overview](https://learn.microsoft.com/azure/load-balancer/load-balancer-overview)
* [Azure Load Balancer Components](https://learn.microsoft.com/azure/load-balancer/components)
* [Create a Public Load Balancer](https://learn.microsoft.com/azure/load-balancer/quickstart-load-balancer-standard-public-portal)
* [Create an Internal Load Balancer](https://learn.microsoft.com/azure/load-balancer/quickstart-load-balancer-standard-internal-portal)
* [Azure Load Balancer Health Probes](https://learn.microsoft.com/azure/load-balancer/load-balancer-custom-probe-overview)
* [Azure Load Balancer Rules](https://learn.microsoft.com/azure/load-balancer/load-balancer-rules-overview)
* [Outbound Rules](https://learn.microsoft.com/azure/load-balancer/outbound-rules)
* [Inbound NAT Rules](https://learn.microsoft.com/azure/load-balancer/inbound-nat-rules)
* [Azure CLI Load Balancer Commands](https://learn.microsoft.com/cli/azure/network/lb)
* [Azure Application Gateway Overview](https://learn.microsoft.com/azure/application-gateway/overview)
* [Azure Traffic Manager Overview](https://learn.microsoft.com/azure/traffic-manager/traffic-manager-overview)
