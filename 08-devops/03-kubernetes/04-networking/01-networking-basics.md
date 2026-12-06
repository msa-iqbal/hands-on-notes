# Kubernetes Networking Basics

Kubernetes networking is the system that enables communication between Pods, Services, nodes, and external clients.

A Kubernetes cluster consists of multiple nodes running application workloads. These workloads need reliable network connectivity regardless of where Pods are scheduled or how frequently they are replaced.

Kubernetes defines a networking model that provides consistent communication between cluster components while allowing different Container Network Interface (CNI) implementations to handle the underlying network infrastructure.

Understanding Kubernetes networking is essential for deploying distributed applications, exposing services, implementing network security, and troubleshooting connectivity problems.

# 🗁 Kubernetes Networking Model

Kubernetes networking follows several fundamental principles:

* Every Pod receives its own IP address.
* Containers within the same Pod share the Pod network namespace and can communicate through `localhost`.
* Pods can communicate with other Pods across nodes without requiring Network Address Translation (NAT) at the Pod-to-Pod layer.
* Agents running on nodes can communicate with Pods on their respective nodes.
* Services provide stable virtual endpoints for accessing dynamic groups of Pods.

These principles provide a consistent networking model across different cluster environments.

```mermaid
flowchart TD
    A["Kubernetes Cluster"] --> B["Node 1"]
    A --> C["Node 2"]

    B --> D["Pod 1: 10.244.1.10"]
    B --> E["Pod 2: 10.244.1.11"]

    C --> F["Pod 3: 10.244.2.10"]
    C --> G["Pod 4: 10.244.2.11"]

    D <-->|"Pod Network"| F
    E <-->|"Pod Network"| G
```

The IP addresses above are illustrative. Actual Pod addresses depend on the cluster's network configuration.

# 🗁 Main Kubernetes Network Components

Kubernetes networking involves several components.

| Component | Responsibility |
|---|---|
| Pod network | Provides connectivity between Pods |
| Node network | Connects Kubernetes nodes |
| Service network | Provides stable virtual IP addresses |
| CNI plugin | Configures container network connectivity |
| kube-proxy | Implements Service networking in many clusters |
| CoreDNS | Provides cluster DNS and Service discovery |
| Ingress controller | Handles HTTP and HTTPS ingress traffic |
| Gateway controller | Implements Gateway API networking |
| NetworkPolicy | Defines permitted Pod communication |

These components work together to provide connectivity across the cluster.

# 🗁 Pod Networking

A Pod is the smallest deployable unit in Kubernetes.

Each Pod receives a unique IP address from the configured Pod network.

For example:

```text
Pod 1: 10.244.1.10
Pod 2: 10.244.1.11
Pod 3: 10.244.2.10
```

Applications can communicate with other Pods using their IP addresses.

However, directly depending on Pod IP addresses is generally discouraged because Pods are temporary resources.

When a Pod is replaced, its new instance may receive a different IP address.

Kubernetes Services solve this problem by providing stable network identities.

# 🗁 Container Networking Inside a Pod

Containers belonging to the same Pod share a network namespace.

This means they share:

* The same Pod IP address.
* Network interfaces.
* Port space.
* Routing configuration.
* Loopback interface.

Containers in the same Pod can communicate using `localhost`.

Example:

```text
Pod IP: 10.244.1.10

Container A: Application
Container B: Logging Agent
```

If the application listens on port `8080`, the logging agent can access it through:

```bash
curl http://localhost:8080
```

Because containers share the same network namespace, they must avoid conflicting port bindings.

# 🗁 Node Networking

Every Kubernetes node has its own network interfaces and IP addresses.

Node networking enables communication between:

* Kubernetes nodes.
* Control-plane components.
* Worker nodes.
* Pod networks.
* External infrastructure.

Inspect node IP addresses:

```bash
kubectl get nodes -o wide
```

Example:

```text
NAME       STATUS   INTERNAL-IP
worker-1   Ready    192.168.1.10
worker-2   Ready    192.168.1.11
worker-3   Ready    192.168.1.12
```

The node network must support the connectivity required by the cluster's networking implementation.

# 🗁 Pod-to-Pod Communication

Kubernetes expects Pods to communicate across nodes without requiring NAT between their Pod IP addresses.

For example:

```text
Node 1
  Pod A: 10.244.1.10

Node 2
  Pod B: 10.244.2.10
```

Pod A can communicate directly with Pod B through the cluster's Pod network.

```mermaid
flowchart LR
    A["Pod A"] --> B["Node 1 Network"]
    B --> C["Cluster Network"]
    C --> D["Node 2 Network"]
    D --> E["Pod B"]
```

The underlying network path is implemented by the CNI plugin and the infrastructure.

Depending on the plugin, communication may use:

* Layer 3 routing.
* Overlay networks.
* VXLAN encapsulation.
* Geneve encapsulation.
* Direct routing.
* eBPF-based forwarding.

# 🗁 Pod-to-Service Communication

Applications generally communicate through Services rather than directly using Pod IP addresses.

A Service provides a stable virtual IP and DNS identity.

For example:

```text
Frontend Pod
     |
     v
backend-service
     |
     v
Backend Pod 1
Backend Pod 2
Backend Pod 3
```

A Service selects eligible Pods using labels and forwards traffic to their endpoints.

Example Service:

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
    - port: 80
      targetPort: 8080
```

Apply it:

```bash
kubectl apply -f backend-service.yaml
```

Applications can access it through:

```bash
curl http://backend-service
```

# 🗁 Kubernetes Network Architecture

A typical Kubernetes cluster contains multiple network layers.

```mermaid
flowchart TD
    A["External Client"] --> B["External Network"]
    B --> C["Ingress / Load Balancer"]
    C --> D["Kubernetes Service"]
    D --> E["Pod Network"]
    E --> F["Application Pods"]

    G["Node Network"] <--> E
    H["CNI Plugin"] --> E
    I["CoreDNS"] --> D
```

The major networking layers are:

**External network**

Handles communication between clients and the cluster.

**Node network**

Connects Kubernetes nodes and infrastructure components.

**Pod network**

Connects Pods across nodes.

**Service network**

Provides stable virtual addresses for accessing application workloads.

**Application network**

Contains application-level communication such as HTTP, HTTPS, gRPC, and database protocols.

# 🗁 Container Network Interface (CNI)

The Container Network Interface is a specification and ecosystem of plugins used to configure container networking.

Kubernetes relies on a compatible networking implementation to provide Pod connectivity.

The CNI plugin is responsible for configuring networking resources such as:

* Network interfaces.
* IP addresses.
* Routes.
* Connectivity between Pods.
* Network isolation and policy enforcement where supported.

Common Kubernetes networking implementations include:

| CNI Plugin | Main Characteristics |
|---|---|
| Calico | Routing, overlay networking, and network policies |
| Cilium | eBPF-based networking, observability, and security |
| Flannel | Lightweight Pod networking |
| Weave Net | Overlay networking and network policy capabilities |
| Antrea | Kubernetes networking based on Open vSwitch |

Each implementation has different capabilities, architecture, and operational requirements.

# 🗁 CNI Architecture

A simplified CNI networking flow looks like this:

```mermaid
flowchart TD
    A["Kubernetes Kubelet"] --> B["Container Runtime"]
    B --> C["CNI Integration"]
    C --> D["CNI Plugin"]
    D --> E["Create Network Interface"]
    D --> F["Assign Pod IP"]
    D --> G["Configure Routes"]
    E --> H["Pod Network"]
    F --> H
    G --> H
```

The container runtime invokes the configured CNI integration when creating or removing container network attachments.

Kubernetes distributions and runtimes may implement this integration differently, but the objective is to provide consistent Pod connectivity.

# 🗁 Inspecting CNI Configuration

On a Kubernetes node, CNI configuration files are commonly stored in:

```bash
/etc/cni/net.d/
```

Inspect the directory:

```bash
ls -l /etc/cni/net.d/
```

CNI plugin binaries are commonly stored in:

```bash
/opt/cni/bin/
```

Inspect available binaries:

```bash
ls -l /opt/cni/bin/
```

The actual paths depend on the node operating system and container runtime configuration.

# 🗁 kube-proxy and Service Networking

`kube-proxy` is a Kubernetes component that implements Service networking in many cluster configurations.

It watches Service and EndpointSlice resources and configures node networking rules to direct traffic to appropriate backend endpoints.

Common operating modes include:

* `iptables`
* `IPVS`
* `nftables` in supported configurations

Some networking implementations replace kube-proxy with their own Service data plane.

For example, Cilium can implement Service load balancing using eBPF.

Inspect kube-proxy Pods:

```bash
kubectl get pods -n kube-system -l k8s-app=kube-proxy
```

Inspect kube-proxy logs:

```bash
kubectl logs -n kube-system \
  -l k8s-app=kube-proxy
```

The labels and deployment configuration depend on the cluster distribution.

# 🗁 Service Networking Flow

A simplified Service traffic path is:

```mermaid
flowchart TD
    A["Client Pod"] --> B["Service ClusterIP"]
    B --> C["Service Data Plane"]
    C --> D["Backend Endpoint Selection"]
    D --> E["Backend Pod 1"]
    D --> F["Backend Pod 2"]
```

The Service data plane translates or forwards traffic to one of the selected backend endpoints.

The exact implementation depends on kube-proxy or the alternative networking data plane.

# 🗁 DNS Networking

Kubernetes DNS allows applications to locate Services using DNS names.

For example:

```text
backend-service.default.svc.cluster.local
```

The DNS server resolves the Service name to its corresponding address.

Inspect the cluster DNS Service:

```bash
kubectl get service -n kube-system kube-dns
```

Inspect CoreDNS Pods:

```bash
kubectl get pods -n kube-system -l k8s-app=kube-dns
```

Test DNS resolution from a Pod:

```bash
kubectl exec -it frontend-pod -- \
  nslookup backend-service
```

DNS resolution and network connectivity are separate operations. A successful lookup does not guarantee that the destination is reachable.

# 🗁 Network Address Translation

Network Address Translation (NAT) modifies IP address information in network packets.

Kubernetes networking implementations may use NAT for certain traffic paths.

Common examples include:

* Pod egress traffic.
* Service virtual IP translation.
* External traffic handling.
* Node-level forwarding.
* Internet access through a node gateway.

However, the Kubernetes Pod-to-Pod networking model expects direct Pod connectivity without requiring NAT between Pods.

The exact NAT behavior depends on the CNI plugin, Service implementation, and network architecture.

# 🗁 NetworkPolicy Basics

NetworkPolicy is a Kubernetes resource used to control network communication involving selected Pods.

It can define:

* Ingress traffic rules.
* Egress traffic rules.
* Allowed Pod selectors.
* Namespace selectors.
* IP address ranges.
* Permitted ports and protocols.

Example:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-backend-ingress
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

This policy allows ingress traffic to selected backend Pods from frontend Pods in the same namespace on TCP port `8080`.

NetworkPolicy enforcement requires a networking implementation that supports it.

# 🗁 Ingress and External Networking

Ingress provides HTTP and HTTPS routing into a Kubernetes cluster.

It commonly supports:

* Host-based routing.
* Path-based routing.
* TLS termination.
* Routing to multiple Services.

An Ingress resource requires an Ingress controller to implement its rules.

Example:

```mermaid
flowchart TD
    A["External Client"] --> B["External Load Balancer"]
    B --> C["Ingress Controller"]
    C --> D["Frontend Service"]
    C --> E["Backend Service"]
    D --> F["Frontend Pods"]
    E --> G["Backend Pods"]
```

For newer Kubernetes networking architectures, Gateway API provides a more expressive model for managing traffic.

# 🗁 Kubernetes Network Ports

Kubernetes clusters require network connectivity between different components.

Some commonly used ports include:

| Port | Protocol | Purpose |
|---|---|---|
| `6443` | TCP | Kubernetes API server |
| `2379-2380` | TCP | etcd client and peer communication |
| `10250` | TCP | Kubelet API |
| `10257` | TCP | kube-controller-manager secure endpoint |
| `10259` | TCP | kube-scheduler secure endpoint |
| `30000-32767` | TCP/UDP | Default NodePort range |

These are common defaults, not a complete firewall specification. Additional ports may be required by the selected CNI plugin, cluster distribution, and infrastructure.

# 🗁 Inspecting Pod Network Information

List Pods with their IP addresses:

```bash
kubectl get pods -o wide
```

Inspect a specific Pod:

```bash
kubectl describe pod frontend-pod
```

Retrieve a Pod IP:

```bash
kubectl get pod frontend-pod \
  -o jsonpath='{.status.podIP}'
```

Inspect node networking information:

```bash
kubectl get nodes -o wide
```

Inspect Services:

```bash
kubectl get services
```

Inspect EndpointSlices:

```bash
kubectl get endpointslices
```

These commands provide a useful overview of the cluster's network resources.

# 🗁 Troubleshooting Kubernetes Networking

When a Kubernetes application cannot communicate with another component, troubleshoot each network layer independently.

**1. Check Pod status**

```bash
kubectl get pods -o wide
```

Confirm that the relevant Pods are running and ready.

**2. Check Pod IP addresses**

```bash
kubectl describe pod POD_NAME
```

Verify that the Pod received a valid IP address.

**3. Check Service configuration**

```bash
kubectl get services
```

Verify Service type, ClusterIP, ports, and selectors.

**4. Check Service endpoints**

```bash
kubectl get endpointslices
```

Confirm that the Service has eligible backend endpoints.

**5. Test DNS resolution**

```bash
kubectl exec -it POD_NAME -- \
  nslookup SERVICE_NAME
```

**6. Test application connectivity**

```bash
kubectl exec -it POD_NAME -- \
  curl http://SERVICE_NAME:PORT
```

Use an image that contains the required diagnostic tools.

**7. Inspect NetworkPolicies**

```bash
kubectl get networkpolicies -A
```

Check whether ingress or egress rules block communication.

**8. Inspect CNI components**

```bash
kubectl get pods -n kube-system
```

Look for unhealthy networking components.

**9. Inspect node connectivity**

Check node addresses, routing tables, firewall rules, and the networking plugin's configuration.

**10. Inspect relevant logs**

```bash
kubectl logs -n kube-system POD_NAME
```

Use the appropriate namespace and Pod name for the networking component being investigated.

# 🗁 Common Kubernetes Networking Problems

| Problem | Possible Cause |
|---|---|
| Pod has no IP address | CNI configuration or IP allocation failure |
| Pods cannot communicate across nodes | Routing, encapsulation, or firewall issue |
| Service has no endpoints | Selector mismatch or unready Pods |
| Service DNS does not resolve | CoreDNS or DNS configuration problem |
| DNS works but connection fails | NetworkPolicy, routing, or application issue |
| External Service is inaccessible | Firewall, load balancer, or NodePort configuration |
| Pod cannot access the internet | Egress routing, NAT, or DNS problem |
| Intermittent connectivity | Network congestion, unhealthy endpoints, or unstable infrastructure |

# 🗁 Kubernetes Networking Best Practices

* Use Services instead of hardcoding Pod IP addresses.
* Select a CNI plugin that matches the cluster's requirements.
* Keep Pod CIDR and Service CIDR ranges non-overlapping with existing infrastructure networks.
* Verify node-to-node connectivity before deploying workloads.
* Apply NetworkPolicies to control workload communication.
* Monitor CNI and DNS components.
* Use appropriate ingress or Gateway API architecture for external HTTP traffic.
* Avoid exposing unnecessary node ports.
* Understand MTU requirements when using encapsulated networks.
* Monitor network latency, packet loss, and bandwidth utilization.
* Document cluster network ranges and firewall requirements.

# 🗁 Key Takeaways

* Kubernetes networking connects Pods, Services, nodes, and external clients.
* Every Pod receives its own IP address.
* Containers inside a Pod share a network namespace.
* Pod-to-Pod communication is designed to work across nodes without NAT at the Pod-to-Pod layer.
* Services provide stable virtual network identities.
* CNI plugins implement Pod networking.
* kube-proxy or an alternative data plane implements Service networking.
* CoreDNS provides cluster DNS and Service discovery.
* NetworkPolicy controls permitted Pod communication when supported by the network implementation.
* Effective troubleshooting requires examining DNS, Services, endpoints, Pods, nodes, and the underlying network independently.
