# Cloud Container Networking

Cloud container networking enables containers and containerized applications to communicate with each other, external clients, cloud services, and other networks.

Unlike traditional applications running directly on virtual machines, containerized applications often consist of multiple independently deployed services. These services need reliable communication, service discovery, traffic routing, network isolation, and security controls.

Cloud container platforms provide networking capabilities through technologies such as:

* Virtual Private Cloud (VPC) and Virtual Network (VNet).
* Container Network Interface (CNI).
* Container network overlays.
* Pod and container IP addressing.
* Kubernetes Services.
* Ingress and Gateway API.
* Cloud load balancers.
* Network policies.
* Service meshes.
* DNS-based service discovery.

Understanding container networking is essential for designing secure, scalable, and reliable cloud-native applications.

# 🗁 Learning Objectives

By the end of this document, you should understand:

* Container networking fundamentals.
* Container network models.
* VPC and VNet integration.
* Container and Pod IP addressing.
* Container Network Interface (CNI).
* Bridge, host, overlay, and macvlan networking.
* Kubernetes networking architecture.
* Service discovery and DNS.
* Ingress, Gateway, and load balancing.
* Network policies and security.
* Cloud container networking services.
* Common networking problems and troubleshooting.

# 🗁 What Is Container Networking?

Container networking is the communication infrastructure that allows containers to exchange data.

A containerized application may contain several services:

* Frontend application.
* Backend API.
* Authentication service.
* Database.
* Background worker.
* Message broker.

These components must communicate through appropriate network paths.

Example architecture:

```mermaid
flowchart TD
    USER["Internet User"] --> LB["Cloud Load Balancer"]
    LB --> FRONT["Frontend Container"]
    FRONT --> API["Backend API Container"]
    API --> AUTH["Authentication Service"]
    API --> DB["Database"]
    API --> QUEUE["Message Queue"]
    QUEUE --> WORKER["Background Worker"]
```

Container networking provides the connectivity required for these components to operate as a distributed application.

# 🗁 Container Networking Fundamentals

Important networking concepts include:

| Concept | Description |
|---|---|
| IP Address | Identifies a network interface. |
| Subnet | Defines an IP address range. |
| Gateway | Provides a path to another network. |
| DNS | Resolves names into IP addresses. |
| Port | Identifies a communication endpoint. |
| Routing | Determines where network packets should go. |
| Firewall | Controls permitted network traffic. |
| NAT | Translates network addresses. |
| Load Balancer | Distributes traffic across multiple targets. |
| Network Interface | Connects a system to a network. |

Containers use these networking concepts through their runtime and platform networking configuration.

# 🗁 Container Network Isolation

Containers commonly use network namespaces on Linux to isolate network resources.

A network namespace can provide separate:

* Network interfaces.
* IP addresses.
* Routing tables.
* Firewall rules.
* Socket and port spaces.

This allows multiple containers to use network resources independently.

```mermaid
flowchart TB
    HOST["Linux Host"]
    HOST --> NS1["Network Namespace A"]
    HOST --> NS2["Network Namespace B"]
    HOST --> NS3["Network Namespace C"]

    NS1 --> A["Container A"]
    NS2 --> B["Container B"]
    NS3 --> C["Container C"]
```

Network isolation does not automatically mean that containers cannot communicate. Their connectivity depends on the network configuration, routing, and security policies.

# 🗁 Container Network Models

Container runtimes and orchestration platforms support different networking models.

Common models include:

* Bridge networking.
* Host networking.
* Overlay networking.
* Macvlan networking.
* None networking.
* CNI-based networking.

Each model has different isolation, performance, and connectivity characteristics.

# 🗁 Bridge Networking

Bridge networking connects containers through a virtual network bridge.

A bridge acts like a virtual Layer 2 switch. Containers attached to the bridge can communicate through their assigned addresses.

A host can also provide NAT and port forwarding to enable external connectivity.

```mermaid
flowchart TB
    INTERNET["External Network"] --> HOST["Container Host"]
    HOST --> BRIDGE["Virtual Bridge"]
    BRIDGE --> C1["Container A"]
    BRIDGE --> C2["Container B"]
    BRIDGE --> C3["Container C"]
```

Characteristics:

* Containers receive addresses from a bridge network.
* Containers on the same bridge can communicate.
* Port publishing can expose container services.
* NAT can provide outbound connectivity.

Example Docker commands:

Create a bridge network:

```bash
docker network create app-network
```

Run containers on the network:

```bash
docker run -d \
  --name frontend \
  --network app-network \
  nginx:stable
```

```bash
docker run -d \
  --name backend \
  --network app-network \
  nginx:stable
```

Inspect the network:

```bash
docker network inspect app-network
```

Containers on the same user-defined Docker bridge can communicate using container names through Docker's embedded DNS.

# 🗁 Host Networking

Host networking allows a container to use the host's network namespace instead of receiving a separate network namespace.

```mermaid
flowchart TB
    HOST["Host Network Namespace"]
    HOST --> C1["Container A"]
    HOST --> C2["Container B"]
    HOST --> SERVICES["Host Network Interfaces"]
```

Characteristics:

* Containers share the host network namespace.
* Separate container IP addressing is not provided in the usual bridge-networking manner.
* Port publishing is generally unnecessary.
* Port conflicts can occur between applications.
* Network isolation is reduced.

Example:

```bash
docker run -d \
  --network host \
  nginx:stable
```

Host networking can be useful for specialized workloads that require direct access to host networking, but it should be selected carefully.

# 🗁 Overlay Networking

Overlay networking creates a logical network across multiple physical or virtual hosts.

It uses encapsulation to transport container traffic across an underlying network.

```mermaid
flowchart TB
    subgraph HOST_A["Host A"]
        C1["Container A"]
        O1["Overlay Network Endpoint"]
        C1 --> O1
    end

    subgraph HOST_B["Host B"]
        C2["Container B"]
        O2["Overlay Network Endpoint"]
        C2 --> O2
    end

    O1 <--> TUNNEL["Encapsulated Network Traffic"]
    TUNNEL <--> O2
```

Characteristics:

* Supports communication across hosts.
* Provides logical network isolation.
* Uses an underlying network for transport.
* May introduce encapsulation overhead.
* Requires appropriate routing and network configuration.

Overlay networking is commonly used in container orchestration environments.

# 🗁 Macvlan Networking

Macvlan allows containers to appear as separate devices on a physical or virtual network.

Each container can have its own MAC address and network identity.

```mermaid
flowchart TB
    NETWORK["Physical Network"]
    NETWORK --> HOST["Container Host"]
    NETWORK --> C1["Container A"]
    NETWORK --> C2["Container B"]
    NETWORK --> C3["Container C"]
```

Characteristics:

* Containers can receive addresses from the external network.
* Each container can appear as a separate network endpoint.
* Useful for integration with certain legacy network environments.
* Requires compatible network infrastructure.
* Can introduce MAC address and port-security constraints.

Macvlan support depends on the underlying network and hosting environment.

# 🗁 None Networking

None networking disables normal container network connectivity.

The container has an isolated network namespace with loopback access but no automatically configured external network connection.

Example:

```bash
docker run -d \
  --network none \
  --name isolated-container \
  nginx:stable
```

This model can be useful for specialized isolated processing tasks.

# 🗁 Container Networking Comparison

| Network Model | Network Isolation | Multi-Host Support | Typical Use |
|---|---|---|---|
| Bridge | Separate network namespace | Not inherently | Local container communication |
| Host | Shares host network | Through host networking | Specialized high-performance workloads |
| Overlay | Logical network isolation | Yes | Distributed container platforms |
| Macvlan | Separate network identity | Depends on underlying network | Direct network integration |
| None | Strong network isolation | No automatic connectivity | Isolated workloads |
| CNI-based | Depends on plugin | Depends on implementation | Kubernetes networking |

# 🗁 Container Network Interface (CNI)

Container Network Interface (CNI) is a specification and ecosystem of plugins for configuring network connectivity for container workloads.

CNI defines how container runtimes and orchestration systems interact with network plugins.

A CNI plugin can perform operations such as:

* Creating network interfaces.
* Assigning IP addresses.
* Configuring routes.
* Connecting workloads to networks.
* Applying network configuration.

Common CNI implementations include:

* Cilium.
* Calico.
* Flannel.
* Antrea.
* Amazon VPC CNI.
* Azure CNI implementations.
* Google Cloud networking integrations.

The exact capabilities depend on the plugin and its configuration.

# 🗁 CNI Architecture

```mermaid
flowchart TD
    K8S["Kubernetes Control Plane"] --> SCHED["Kubernetes Scheduler"]
    SCHED --> KUBELET["Kubelet"]
    KUBELET --> RUNTIME["Container Runtime"]
    RUNTIME --> CNI["CNI Plugin"]
    CNI --> IPAM["IP Address Management"]
    CNI --> INTERFACE["Network Interface"]
    INTERFACE --> POD["Application Pod"]
```

When a Pod is created, the node's container runtime and networking integration arrange its network connectivity.

CNI plugins may also provide additional functionality such as routing, policy enforcement, encryption, and observability.

# 🗁 CNI IP Address Management

IP Address Management (IPAM) is responsible for allocating and tracking IP addresses for network interfaces.

In container environments, IPAM may allocate addresses from:

* Node-specific Pod ranges.
* VPC or VNet subnet ranges.
* Overlay network address pools.
* Other configured IP address pools.

Important considerations:

* Available address capacity.
* Subnet size.
* Pod density per node.
* Address allocation limits.
* IP exhaustion.
* Routing between network ranges.

Poor IP planning can prevent new Pods or nodes from obtaining addresses.

# 🗁 Cloud VPC and Container Networking

Cloud container platforms commonly integrate container workloads with a Virtual Private Cloud.

A VPC provides logically isolated networking resources.

These resources can include:

* Subnets.
* Route tables.
* Internet gateways.
* NAT gateways.
* Firewall rules.
* Private endpoints.
* Load balancers.
* Network interfaces.

```mermaid
flowchart TB
    INTERNET["Internet"] --> IGW["Internet Gateway"]
    IGW --> VPC["Cloud VPC"]

    subgraph VPC["Cloud VPC"]
        PUBLIC["Public Subnet"]
        PRIVATE["Private Subnet"]
        DB["Database Subnet"]

        PUBLIC --> LB["Load Balancer"]
        PRIVATE --> NODES["Container Nodes"]
        NODES --> PODS["Application Pods"]
        PODS --> DB
    end
```

A VPC provides the underlying network environment, while the container platform manages workload-specific connectivity.

# 🗁 VPC Networking Models

Container platforms can connect workloads to cloud networks in different ways.

**Direct VPC integration**

Workloads receive addresses that are routable within the cloud network.

**Overlay networking**

Workloads use a separate logical address space and communicate through encapsulated or routed traffic.

**Secondary IP networking**

Workloads receive addresses from secondary IP ranges associated with cloud network subnets.

**Network interface-based networking**

Workloads or nodes use cloud network interfaces to connect to VPC resources.

The selected model affects routing, IP consumption, firewall behavior, and workload connectivity.

# 🗁 Kubernetes Networking Model

Kubernetes defines a networking model with several important expectations:

* Each Pod receives its own IP address.
* Containers within a Pod share the Pod network namespace.
* Containers within a Pod can communicate using localhost.
* Pods can communicate with other Pods according to the cluster network implementation.
* Services provide stable access to changing Pod endpoints.

Kubernetes does not require one universal networking implementation. A network plugin or cloud integration provides the actual connectivity.

# 🗁 Pod Networking

A Pod is the smallest deployable unit in Kubernetes.

Each Pod receives a cluster network identity, typically represented by a Pod IP address.

Containers within the same Pod share the network namespace.

This means they share:

* Pod IP address.
* Network interfaces.
* Port space.
* Network namespace.

```mermaid
flowchart TB
    POD["Kubernetes Pod"]
    POD --> NS["Shared Network Namespace"]
    NS --> C1["Application Container"]
    NS --> C2["Sidecar Container"]
    NS --> IP["Pod IP Address"]
    C1 <-->|"localhost"| C2
```

Containers within a Pod can communicate through localhost, but they must use different listening ports when running on the same IP address.

# 🗁 Pod-to-Pod Communication

Kubernetes workloads communicate through Pod IP addresses or higher-level Service abstractions.

Pods may run on the same node or different nodes.

```mermaid
flowchart TB
    subgraph NODE_A["Worker Node A"]
        P1["Pod A"]
    end

    subgraph NODE_B["Worker Node B"]
        P2["Pod B"]
    end

    P1 --> NETWORK["Cluster Network"]
    NETWORK --> P2
```

The networking implementation determines how Pod traffic moves between nodes.

Depending on the implementation, this can involve:

* Native VPC routing.
* Overlay tunnels.
* Encapsulation.
* Virtual network interfaces.
* Cloud network routing.

# 🗁 Kubernetes Service Networking

Pods are temporary resources. They can be replaced, rescheduled, or recreated with different IP addresses.

A Kubernetes Service provides a stable endpoint for accessing a group of Pods.

Example:

```mermaid
flowchart TB
    CLIENT["Client Pod"] --> SERVICE["Kubernetes Service"]
    SERVICE --> P1["Backend Pod 1"]
    SERVICE --> P2["Backend Pod 2"]
    SERVICE --> P3["Backend Pod 3"]
```

A Service uses label selectors to identify its backend Pods.

Example:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: backend-service
spec:
  type: ClusterIP
  selector:
    app: backend
  ports:
    - name: http
      port: 80
      targetPort: 8080
      protocol: TCP
```

Apply the configuration:

```bash
kubectl apply -f service.yaml
```

Inspect the Service:

```bash
kubectl get services
kubectl describe service backend-service
```

Inspect its endpoints:

```bash
kubectl get endpoints backend-service
```

For newer Kubernetes environments, EndpointSlices provide a scalable representation of Service backends:

```bash
kubectl get endpointslices \
  -l kubernetes.io/service-name=backend-service
```

# 🗁 Kubernetes DNS and Service Discovery

Kubernetes provides DNS-based service discovery.

Applications can access Services using DNS names rather than hardcoded Pod IP addresses.

A typical Service DNS name follows this format:

```text
SERVICE_NAME.NAMESPACE.svc.CLUSTER_DOMAIN
```

Example:

```text
backend-service.default.svc.cluster.local
```

Applications in the same namespace can commonly access the Service using its short name:

```text
backend-service
```

DNS-based discovery provides a stable naming mechanism even when backend Pods change.

# 🗁 Kubernetes Service Types

Kubernetes supports several Service types.

| Type | Purpose |
|---|---|
| ClusterIP | Internal cluster access. |
| NodePort | Exposes a Service through a port on each node. |
| LoadBalancer | Requests an external or internal load balancer through the platform integration. |
| ExternalName | Maps a Service name to an external DNS name. |

The Service type determines how the application is exposed, but the actual implementation depends on the cluster networking environment.

# 🗁 Ingress Networking

Ingress provides HTTP and HTTPS routing to Services within a Kubernetes cluster.

An Ingress resource defines routing rules, while an Ingress controller implements those rules.

Typical capabilities include:

* Host-based routing.
* Path-based routing.
* TLS termination.
* Backend Service selection.
* Integration with external load balancers.

```mermaid
flowchart TB
    USER["Internet Client"] --> LB["External Load Balancer"]
    LB --> CTRL["Ingress Controller"]
    CTRL --> ROUTE["Ingress Rules"]
    ROUTE --> S1["Frontend Service"]
    ROUTE --> S2["API Service"]
    S1 --> P1["Frontend Pods"]
    S2 --> P2["API Pods"]
```

Example Ingress:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: application-ingress
spec:
  ingressClassName: nginx
  rules:
    - host: app.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend-service
                port:
                  number: 80
```

The example assumes an NGINX Ingress controller is installed and configured.

Ingress resources do not provide routing by themselves. A compatible controller must implement them.

# 🗁 Kubernetes Gateway API

Gateway API provides a more expressive approach to Kubernetes traffic management.

It separates infrastructure-level gateway configuration from application routing configuration.

Important resources include:

* GatewayClass.
* Gateway.
* HTTPRoute.
* GRPCRoute.
* TCPRoute.
* TLSRoute.

The availability of individual route types depends on the implementation.

```mermaid
flowchart TB
    ADMIN["Platform Administrator"] --> GC["GatewayClass"]
    GC --> GW["Gateway"]
    APP["Application Team"] --> ROUTE["HTTPRoute"]
    ROUTE --> GW
    GW --> SERVICE["Kubernetes Service"]
    SERVICE --> PODS["Application Pods"]
```

Gateway API supports more advanced routing models than traditional Ingress, including richer traffic matching and infrastructure delegation.

# 🗁 Load Balancing

Load balancing distributes incoming traffic across multiple application instances.

Container platforms can use several load balancing layers.

**External load balancing**

Distributes traffic from clients or the internet to application endpoints.

**Internal load balancing**

Distributes traffic between services inside a private cloud network.

**Service-level load balancing**

Distributes traffic between healthy Pod endpoints.

**Application-level load balancing**

Uses application or proxy logic to distribute requests.

```mermaid
flowchart TB
    CLIENTS["Clients"] --> EXT["External Load Balancer"]
    EXT --> INGRESS["Ingress / Gateway"]
    INGRESS --> SERVICE["Kubernetes Service"]
    SERVICE --> P1["Pod 1"]
    SERVICE --> P2["Pod 2"]
    SERVICE --> P3["Pod 3"]
```

The load balancing behavior depends on the platform, traffic protocol, health checks, and routing configuration.

# 🗁 Container Network Security

Container networking must be protected against unauthorized communication.

Security controls include:

* Network segmentation.
* Firewall rules.
* Network policies.
* Private subnets.
* Private endpoints.
* TLS encryption.
* Service authentication.
* Egress restrictions.
* Ingress restrictions.
* Network monitoring.

A secure container network should allow only the communication required by each workload.

# 🗁 Kubernetes Network Policies

Kubernetes NetworkPolicy resources control allowed network communication for selected Pods.

They can define:

* Ingress rules.
* Egress rules.
* Allowed Pod selectors.
* Namespace selectors.
* IP block restrictions.
* Port and protocol restrictions.

Example:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: backend-policy
  namespace: default
spec:
  podSelector:
    matchLabels:
      app: backend
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: frontend
      ports:
        - protocol: TCP
          port: 8080
```

This policy permits ingress to selected backend Pods on TCP port 8080 from matching frontend Pods in the same namespace.

Important considerations:

* NetworkPolicy enforcement requires a compatible network plugin.
* Policies are additive.
* A Pod with no selecting ingress policy is generally non-isolated for ingress.
* Egress isolation and rules must be configured separately.
* Policies do not replace application authentication or encryption.

# 🗁 Network Segmentation

Network segmentation divides infrastructure into separate communication zones.

Example:

```mermaid
flowchart TB
    INTERNET["Internet"]
    INTERNET --> PUBLIC["Public Network Zone"]

    PUBLIC --> FRONT["Frontend Workloads"]
    FRONT --> PRIVATE["Private Application Zone"]

    PRIVATE --> API["Backend API"]
    API --> DATA["Database Zone"]

    DATA --> DB["Database"]
```

Segmentation helps reduce unauthorized access and limits the impact of compromised workloads.

Possible segmentation boundaries include:

* VPCs and subnets.
* Kubernetes namespaces.
* Network policies.
* Security groups.
* Firewall rules.
* Dedicated node pools.
* Service mesh authorization policies.

# 🗁 Container Network Encryption

Network encryption protects data while it moves between services.

Common approaches include:

* HTTPS using TLS.
* Mutual TLS (mTLS).
* Encrypted VPN connections.
* Service mesh encryption.
* Cloud provider private networking features.

TLS protects application communication, while mTLS also authenticates both communication endpoints.

Private network connectivity alone does not guarantee that application traffic is encrypted.

# 🗁 Service Mesh Networking

A service mesh provides infrastructure for managing communication between microservices.

Common service mesh capabilities include:

* Service-to-service encryption.
* Traffic routing.
* Service identity.
* Retries and timeouts.
* Circuit breaking.
* Observability.
* Access control.

A service mesh may use sidecar proxies or other data-plane architectures.

```mermaid
flowchart TB
    subgraph POD_A["Application Pod A"]
        APP_A["Application"]
        PROXY_A["Proxy"]
        APP_A <--> PROXY_A
    end

    subgraph POD_B["Application Pod B"]
        APP_B["Application"]
        PROXY_B["Proxy"]
        APP_B <--> PROXY_B
    end

    PROXY_A <-->|"Managed Service Traffic"| PROXY_B
    CONTROL["Mesh Control Plane"] --> PROXY_A
    CONTROL --> PROXY_B
```

Examples of service mesh technologies include:

* Istio.
* Linkerd.
* Consul service mesh.

A service mesh is not a replacement for the underlying container network. It adds traffic-management and security capabilities on top of network connectivity.

# 🗁 Cloud Container Networking on AWS

Amazon Web Services provides networking capabilities for ECS and EKS workloads.

Important components include:

* Amazon VPC.
* Public and private subnets.
* VPC route tables.
* Security groups.
* Network ACLs.
* Elastic Network Interfaces.
* Elastic Load Balancing.
* AWS PrivateLink.
* Amazon Route 53.

**Amazon ECS networking**

ECS supports multiple networking modes.

| Mode | Description |
|---|---|
| `awsvpc` | Tasks receive their own elastic network interface or supported branch interface configuration. |
| `bridge` | Containers use Docker bridge networking on supported EC2 configurations. |
| `host` | Containers share the host network namespace on supported EC2 configurations. |
| `none` | Containers do not receive normal network connectivity. |

Fargate tasks use the `awsvpc` networking model.

**Amazon EKS networking**

EKS integrates with the Amazon VPC CNI plugin.

The VPC CNI assigns VPC addresses to Pods through network interfaces attached to worker nodes, according to its configuration.

Other networking solutions can provide alternative networking capabilities.

# 🗁 AWS Container Network Architecture

```mermaid
flowchart TB
    INTERNET["Internet"] --> ALB["Application Load Balancer"]

    subgraph VPC["Amazon VPC"]
        subgraph PUBLIC["Public Subnet"]
            ALB
            NAT["NAT Gateway"]
        end

        subgraph PRIVATE["Private Subnet"]
            NODE1["EKS Node"]
            NODE2["EKS Node"]
            POD1["Pod A"]
            POD2["Pod B"]
            NODE1 --> POD1
            NODE2 --> POD2
        end

        DB["Private Database"]
    end

    ALB --> POD1
    ALB --> POD2
    POD1 --> DB
    POD2 --> DB
    NAT --> INTERNET
```

# 🗁 Cloud Container Networking on Azure

Microsoft Azure provides networking capabilities for AKS and other container services.

Important components include:

* Azure Virtual Network.
* Subnets.
* Network Security Groups.
* Azure Load Balancer.
* Application Gateway.
* Azure NAT Gateway.
* Azure Private Link.
* Azure DNS.
* Azure Firewall.

**AKS networking**

AKS supports different network models and configurations.

Common options include:

* Azure CNI networking.
* Azure CNI Overlay.
* Kubenet in supported existing configurations and migration scenarios.

Azure CNI networking assigns addresses from Azure network ranges according to the selected implementation.

Azure CNI Overlay uses a separate Pod address range while maintaining integration with the Azure virtual network.

The appropriate model depends on address planning, workload connectivity, network policy requirements, and AKS configuration.

# 🗁 Azure Container Network Architecture

```mermaid
flowchart TB
    INTERNET["Internet"] --> APPGW["Application Gateway / Load Balancer"]

    subgraph VNET["Azure Virtual Network"]
        subgraph PUBLIC["Ingress Subnet"]
            APPGW
        end

        subgraph PRIVATE["AKS Node Subnet"]
            NODE1["AKS Node"]
            NODE2["AKS Node"]
            POD1["Application Pod"]
            POD2["Application Pod"]
            NODE1 --> POD1
            NODE2 --> POD2
        end

        DB["Private Database"]
    end

    APPGW --> POD1
    APPGW --> POD2
    POD1 --> DB
    POD2 --> DB
```

# 🗁 Cloud Container Networking on Google Cloud

Google Cloud provides container networking capabilities through GKE and Cloud Run.

Important components include:

* Google Cloud VPC.
* Subnets.
* Alias IP ranges.
* VPC firewall rules.
* Cloud Load Balancing.
* Cloud NAT.
* Private Service Connect.
* Cloud DNS.
* Network Connectivity Center.

**GKE networking**

GKE commonly uses VPC-native networking.

VPC-native clusters allocate Pod IP addresses from secondary IP ranges associated with the cluster's subnet.

Service IP addresses use a separate configured range.

This design integrates Pod networking with Google Cloud VPC routing.

# 🗁 Google Cloud Container Network Architecture

```mermaid
flowchart TB
    INTERNET["Internet"] --> LB["Cloud Load Balancer"]

    subgraph VPC["Google Cloud VPC"]
        subgraph SUBNET["GKE Subnet"]
            NODES["GKE Nodes"]
            PODS["Application Pods"]
            SERVICES["Kubernetes Services"]
            NODES --> PODS
            PODS --> SERVICES
        end

        DB["Cloud SQL / Other Private Services"]
    end

    LB --> SERVICES
    SERVICES --> PODS
    PODS --> DB
```

Cloud Run networking differs from GKE. Cloud Run services use managed networking and can be configured for access to VPC resources through supported VPC connectivity options.

# 🗁 Cloud Networking Comparison

| Capability | AWS | Azure | Google Cloud |
|---|---|---|---|
| Virtual Network | Amazon VPC | Azure VNet | Google Cloud VPC |
| Kubernetes Service | EKS | AKS | GKE |
| Container Registry | ECR | ACR | Artifact Registry |
| Network Security | Security Groups, NACLs | NSGs, Azure Firewall | VPC Firewall Rules |
| Load Balancing | Elastic Load Balancing | Azure Load Balancer, Application Gateway | Cloud Load Balancing |
| Private Connectivity | PrivateLink | Private Link | Private Service Connect |
| Managed DNS | Route 53 | Azure DNS | Cloud DNS |
| NAT | NAT Gateway | NAT Gateway | Cloud NAT |

# 🗁 Container Networking and DNS

DNS is essential for service discovery and application communication.

Common DNS use cases include:

* Resolving Kubernetes Service names.
* Resolving external domain names.
* Connecting applications to databases.
* Discovering internal services.
* Resolving private cloud service endpoints.

Example application configuration:

```env
DATABASE_HOST=database.internal.example.com
API_BASE_URL=http://backend-service.default.svc.cluster.local
```

Avoid hardcoding temporary Pod IP addresses into application configuration.

Use stable Service names or managed DNS records.

# 🗁 Container Network Performance

Network performance directly affects distributed application behavior.

Important factors include:

* Network latency.
* Bandwidth.
* Packet loss.
* Connection count.
* DNS resolution time.
* Routing complexity.
* Network interface capacity.
* Encapsulation overhead.
* Load balancer processing.
* Cross-zone and cross-region traffic.

Performance optimization techniques:

* Keep frequently communicating services close together when appropriate.
* Reduce unnecessary cross-region traffic.
* Use connection pooling.
* Apply appropriate request timeouts.
* Avoid excessive network hops.
* Monitor DNS resolution.
* Choose appropriate network interfaces and instance types.
* Measure actual throughput and latency.

# 🗁 Container Networking Observability

Network observability helps identify communication failures and performance bottlenecks.

Useful signals include:

| Metric | Purpose |
|---|---|
| Network Throughput | Measures bytes transmitted and received. |
| Packet Loss | Identifies dropped packets. |
| Connection Count | Shows active connections. |
| Network Latency | Measures communication delay. |
| DNS Latency | Measures name resolution performance. |
| Connection Errors | Identifies failed connection attempts. |
| Retransmissions | Indicates possible network problems. |
| Network Policy Drops | Identifies blocked traffic. |

Common tools include:

* `ping`.
* `curl`.
* `traceroute`.
* `dig`.
* `nslookup`.
* `ss`.
* `tcpdump`.
* Wireshark.
* Cloud network monitoring tools.
* CNI-specific observability tools.

# 🗁 Troubleshooting Container Networking

**Container cannot reach another container**

Possible causes:

* Containers are on different networks.
* Incorrect DNS name.
* Firewall restrictions.
* Incorrect port configuration.
* Application not listening on the expected interface.

Useful commands:

```bash
docker network ls
docker network inspect app-network
docker inspect CONTAINER_NAME
```

**Pod cannot communicate with another Pod**

Possible causes:

* CNI plugin problems.
* Incorrect network routing.
* NetworkPolicy restrictions.
* IP address conflicts or exhaustion.
* Node networking issues.

Useful commands:

```bash
kubectl get pods -o wide
kubectl get nodes
kubectl get networkpolicies
kubectl describe pod POD_NAME
```

**Service cannot reach backend Pods**

Possible causes:

* Incorrect Service selector.
* No ready backend Pods.
* Incorrect target port.
* Application listening on the wrong interface.

Useful commands:

```bash
kubectl get services
kubectl get endpoints SERVICE_NAME
kubectl get endpointslices
kubectl describe service SERVICE_NAME
```

**DNS resolution fails**

Possible causes:

* CoreDNS unavailable.
* Incorrect Service name.
* Incorrect namespace.
* DNS configuration problems.
* Network connectivity restrictions.

Useful commands:

```bash
kubectl get pods -n kube-system
kubectl get services -n kube-system
kubectl logs -n kube-system DEPLOYMENT_NAME
```

From a diagnostic Pod:

```bash
nslookup backend-service.default.svc.cluster.local
```

**External access fails**

Possible causes:

* Missing load balancer configuration.
* Incorrect firewall rules.
* Incorrect routing.
* Missing public IP address.
* Incorrect Ingress controller configuration.
* Application health checks failing.

Useful commands:

```bash
kubectl get ingress
kubectl get services
kubectl describe ingress INGRESS_NAME
kubectl get events --sort-by=.metadata.creationTimestamp
```

# 🗁 Container Networking Best Practices

* Plan VPC and subnet address ranges before deploying clusters.
* Reserve sufficient Pod and Service IP capacity.
* Use private networking for internal workloads.
* Apply least-privilege firewall rules.
* Use Kubernetes NetworkPolicies where supported.
* Prefer stable Service names over Pod IP addresses.
* Use appropriate Ingress or Gateway implementations.
* Encrypt sensitive service-to-service traffic.
* Use private endpoints for supported cloud services.
* Monitor DNS and network performance.
* Avoid unnecessary cross-region communication.
* Configure health checks for load-balanced services.
* Document network dependencies and traffic flows.
* Test connectivity from the same network context as the application.
* Review network costs, including data transfer and load balancing.

# 🗁 Practical Lab: Docker Container Networking

**Objective**

Create a custom Docker network and test communication between two containers.

**Step 1: Create a network**

```bash
docker network create hands-on-network
```

**Step 2: Run a backend container**

```bash
docker run -d \
  --name backend \
  --network hands-on-network \
  nginx:stable
```

**Step 3: Run a client container**

```bash
docker run -it --rm \
  --name network-client \
  --network hands-on-network \
  busybox sh
```

**Step 4: Test DNS resolution**

Inside the client container:

```bash
nslookup backend
```

**Step 5: Test connectivity**

```bash
wget -qO- http://backend
```

The response should contain the NGINX welcome page.

**Step 6: Inspect the network**

From another terminal:

```bash
docker network inspect hands-on-network
```

**Step 7: Clean up**

```bash
docker rm -f backend
docker network rm hands-on-network
```

# 🗁 Practical Lab: Kubernetes Service Networking

**Objective**

Deploy a backend application and expose it through a Kubernetes Service.

**Step 1: Create a Deployment**

```bash
kubectl create deployment network-backend \
  --image=nginx:stable
```

**Step 2: Expose the Deployment internally**

```bash
kubectl expose deployment network-backend \
  --name=backend-service \
  --port=80 \
  --target-port=80
```

**Step 3: Verify the Service**

```bash
kubectl get services
kubectl get endpoints backend-service
```

**Step 4: Start a temporary client**

```bash
kubectl run network-client \
  --image=busybox \
  --restart=Never \
  --command -- sleep 3600
```

**Step 5: Test DNS resolution**

```bash
kubectl exec network-client -- \
  nslookup backend-service
```

**Step 6: Test HTTP communication**

```bash
kubectl exec network-client -- \
  wget -qO- http://backend-service
```

**Step 7: Inspect network resources**

```bash
kubectl get pods -o wide
kubectl get services
kubectl get endpointslices
```

**Step 8: Clean up**

```bash
kubectl delete pod network-client
kubectl delete service backend-service
kubectl delete deployment network-backend
```

# 🗁 Knowledge Check

1. What is container networking?
2. What is a Linux network namespace?
3. How does bridge networking work?
4. What is the difference between bridge and host networking?
5. What is overlay networking?
6. What is the purpose of CNI?
7. What does IPAM manage?
8. How does a VPC support container networking?
9. What is the Kubernetes Pod networking model?
10. Why do Kubernetes applications use Services?
11. What is the purpose of CoreDNS?
12. What is the difference between Ingress and Gateway API?
13. How does a Kubernetes NetworkPolicy control communication?
14. What is the role of a service mesh?
15. How does AWS VPC CNI integrate EKS Pods with VPC networking?
16. What is VPC-native networking in GKE?
17. How can you troubleshoot Kubernetes Service connectivity?
18. Why should cloud container networks be designed with sufficient IP address capacity?

# 🗁 Summary

Cloud container networking provides the connectivity required for containerized applications to communicate securely and reliably.

Important technologies and concepts include:

* Container network namespaces.
* Bridge, host, overlay, and macvlan networking.
* Container Network Interface.
* VPC and VNet integration.
* Kubernetes Pod networking.
* Services and DNS discovery.
* Ingress and Gateway API.
* Load balancing.
* Network policies.
* Service meshes.
* Cloud-native network security and observability.

A well-designed container network combines reliable connectivity, clear traffic boundaries, appropriate IP address planning, strong security controls, and continuous monitoring.
