# NodePort Services

NodePort is a Kubernetes Service type that exposes an application through a static port on the IP address of each eligible cluster node. It allows clients outside the cluster to access workloads without requiring an external load balancer.

NodePort is commonly used for development environments, testing, demonstrations, and clusters where external load-balancing infrastructure is unavailable.

# 🗁 How NodePort Works

A NodePort Service exposes an application through three network components:

* **Node IP:** The IP address of a Kubernetes node.
* **NodePort:** A port opened on the node, normally within the range `30000–32767`.
* **Service port:** The port exposed by the Kubernetes Service.

Kubernetes forwards traffic from the NodePort to the Service and then to one of its selected backend Pods.

```mermaid
flowchart TD
    A["External Client"] -->|"Node IP : 30080"| B["Kubernetes Node"]
    B --> C["NodePort Service"]
    C --> D["Service Port : 80"]
    D --> E["Pod 1 : 8080"]
    D --> F["Pod 2 : 8080"]
```

For example, if a cluster node has the IP address `192.168.1.10` and the Service uses NodePort `30080`, clients can access the application through:

```text
http://192.168.1.10:30080
```

The request can be forwarded to any healthy, eligible backend Pod selected by the Service.

# 🗁 NodePort Architecture

A NodePort Service builds on the ClusterIP Service functionality.

When a NodePort Service is created, Kubernetes normally provides:

1. A ClusterIP for internal cluster communication.
2. A Service port for accessing the Service.
3. A NodePort for accessing the Service through node addresses.

The traffic path is:

```text
External Client
      |
      v
Node IP:NodePort
      |
      v
NodePort Service
      |
      v
ClusterIP
      |
      v
Backend Pod
```

The ClusterIP remains available for communication from other workloads inside the cluster.

# 🗁 Creating a NodePort Service

A NodePort Service can be created using a Kubernetes manifest.

Create a file named `node-port-service.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-nodeport
  labels:
    app: web
spec:
  type: NodePort

  selector:
    app: web

  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: 8080
      nodePort: 30080
```

Apply the manifest:

```bash
kubectl apply -f node-port-service.yaml
```

Verify the Service:

```bash
kubectl get services
```

Example output:

```text
NAME           TYPE       CLUSTER-IP      EXTERNAL-IP   PORT(S)
web-nodeport   NodePort   10.96.120.15    <none>        80:30080/TCP
```

The output indicates:

* Service type: `NodePort`
* ClusterIP: `10.96.120.15`
* Service port: `80`
* NodePort: `30080`
* Protocol: `TCP`

# 🗁 Understanding NodePort Configuration

The important fields in a NodePort Service are:

| Field | Description |
|---|---|
| `type` | Defines the Service type as `NodePort` |
| `selector` | Identifies the Pods receiving traffic |
| `port` | Port exposed by the Service |
| `targetPort` | Port on the backend containers |
| `nodePort` | Port exposed on cluster nodes |
| `protocol` | Network protocol, usually TCP or UDP |

The relationship between these ports is:

```text
Node IP : 30080
       |
       v
Service Port : 80
       |
       v
Pod Port : 8080
```

The `nodePort` field is optional. If omitted, Kubernetes automatically allocates an available port from the configured NodePort range.

# 🗁 Accessing a NodePort Service

First, retrieve the IP addresses of cluster nodes:

```bash
kubectl get nodes -o wide
```

Example output:

```text
NAME       STATUS   INTERNAL-IP
worker-1   Ready    192.168.1.10
worker-2   Ready    192.168.1.11
```

If the NodePort is `30080`, access the application using either node address:

```bash
curl http://192.168.1.10:30080
```

```bash
curl http://192.168.1.11:30080
```

The exact accessibility of these addresses depends on network routing, firewall rules, node configuration, and the cluster's networking implementation.

# 🗁 Automatic NodePort Allocation

Kubernetes can automatically assign a NodePort when the `nodePort` field is omitted.

Example:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-nodeport
spec:
  type: NodePort

  selector:
    app: web

  ports:
    - port: 80
      targetPort: 8080
```

Create the Service:

```bash
kubectl apply -f node-port-service.yaml
```

Inspect the allocated port:

```bash
kubectl get service web-nodeport
```

Example:

```text
NAME           TYPE       CLUSTER-IP      EXTERNAL-IP   PORT(S)
web-nodeport   NodePort   10.96.120.15    <none>        80:31245/TCP
```

In this example, Kubernetes allocated NodePort `31245`.

The default NodePort range is `30000–32767`, although cluster administrators can configure a different range.

# 🗁 NodePort Traffic Distribution

A NodePort Service can distribute traffic across multiple backend Pods.

For example, a Deployment may run three replicas:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 3

  selector:
    matchLabels:
      app: web

  template:
    metadata:
      labels:
        app: web

    spec:
      containers:
        - name: web
          image: nginx:stable
          ports:
            - containerPort: 8080
```

The Pods must actually listen on the configured `targetPort`. The example above illustrates the configuration relationship; the standard NGINX image listens on port `80` by default, so use `containerPort: 80` and `targetPort: 80` unless NGINX has been reconfigured to listen on `8080`.

The NodePort Service can then distribute connections among the selected endpoints.

```mermaid
flowchart TD
    A["External Client"] --> B["Node IP : 30080"]
    B --> C["NodePort Service"]
    C --> D["Service Routing"]
    D --> E["Pod 1"]
    D --> F["Pod 2"]
    D --> G["Pod 3"]
```

Traffic distribution is implemented by the cluster's Service networking data plane. It should not be assumed that every request is evenly distributed or that each request from the same client reaches a different Pod.

# 🗁 External Traffic Policy

NodePort Services support the `externalTrafficPolicy` field.

It controls how externally received traffic is routed to backend endpoints.

There are two supported values:

| Policy | Behavior |
|---|---|
| `Cluster` | Traffic can be forwarded to endpoints on any node |
| `Local` | Traffic is forwarded only to endpoints local to the receiving node |

The default is `Cluster`.

**Cluster policy:**

```yaml
spec:
  type: NodePort
  externalTrafficPolicy: Cluster
```

With `Cluster`, a request arriving at one node can be forwarded to a Pod running on another node.

**Local policy:**

```yaml
spec:
  type: NodePort
  externalTrafficPolicy: Local
```

With `Local`, only locally available endpoints receive externally routed traffic.

This can preserve the original client source IP, depending on the networking implementation, because cross-node forwarding and its associated source NAT can be avoided.

However, a node without a local endpoint might not forward the request to a Pod on another node. External traffic must therefore be directed toward nodes that have local endpoints.

# 🗁 NodePort Firewall Requirements

External access to a NodePort requires the relevant network paths to be permitted.

For example, if the Service uses TCP port `30080`, the environment must allow traffic to that port on the intended node addresses.

Check the following:

* Host firewall rules.
* Cloud security groups and network ACLs.
* Network routing between clients and cluster nodes.
* Kubernetes node firewall configuration.
* Whether the NodePort is reachable through the node's configured interfaces.

A Service can be correctly configured while remaining inaccessible because of external network restrictions.

# 🗁 Managing NodePort Services

Inspect a Service:

```bash
kubectl get service web-nodeport
```

Display detailed Service information:

```bash
kubectl describe service web-nodeport
```

Inspect its YAML configuration:

```bash
kubectl get service web-nodeport -o yaml
```

List all Services:

```bash
kubectl get services --all-namespaces
```

Inspect the Service's backend endpoints:

```bash
kubectl get endpoints web-nodeport
```

For newer Kubernetes workflows, inspect EndpointSlices:

```bash
kubectl get endpointslices \
  -l kubernetes.io/service-name=web-nodeport
```

Delete the Service:

```bash
kubectl delete service web-nodeport
```

# 🗁 NodePort Troubleshooting

If an application is inaccessible through NodePort, investigate the request path systematically.

**1. Verify the Service**

```bash
kubectl get service web-nodeport
```

Confirm that the Service type is `NodePort` and that the expected port is allocated.

**2. Verify the NodePort**

```bash
kubectl describe service web-nodeport
```

Check the Service port, target port, NodePort, and endpoint information.

**3. Verify the backend Pods**

```bash
kubectl get pods -l app=web
```

Check whether the Pods are running and ready.

**4. Verify Service endpoints**

```bash
kubectl get endpoints web-nodeport
```

If there are no endpoints, investigate selector mismatches, Pod readiness, and namespace configuration.

**5. Verify node addresses**

```bash
kubectl get nodes -o wide
```

Use an address reachable from the client network.

**6. Verify application connectivity**

Test the application inside a Pod or through an appropriate internal path to confirm that it is listening on the configured `targetPort`.

**7. Verify firewall and routing**

Check whether the NodePort is permitted between the external client and the node.

**8. Inspect cluster networking**

Investigate kube-proxy or the cluster's alternative Service networking implementation, along with relevant node networking components.

# 🗁 NodePort Advantages

* Provides external access without requiring a dedicated cloud load balancer.
* Works with many on-premises Kubernetes environments.
* Exposes a predictable port when explicitly configured.
* Supports multiple backend Pods.
* Automatically creates a ClusterIP Service as part of the configuration.
* Can be useful for development, testing, and simple external access.

# 🗁 NodePort Limitations

* Uses a relatively high port number by default.
* Exposes the application through node addresses rather than a dedicated application endpoint.
* Requires appropriate network routing and firewall configuration.
* Does not automatically provide DNS names or TLS termination.
* Exposes a port on cluster nodes, increasing the externally reachable surface.
* Requires additional infrastructure for production-grade external traffic management in many environments.
* Does not provide the same managed load-balancing capabilities as a LoadBalancer Service.

# 🗁 NodePort vs ClusterIP

| Feature | ClusterIP | NodePort |
|---|---|---|
| Internal cluster access | Yes | Yes |
| External node access | No, by default | Yes |
| ClusterIP allocation | Yes | Yes |
| NodePort allocation | No | Yes |
| Typical use | Internal services | External access and testing |

# 🗁 NodePort vs LoadBalancer

| Feature | NodePort | LoadBalancer |
|---|---|---|
| External access | Through node IP and port | Through external load-balancer address |
| Dedicated load balancer | Not required | Usually requires provider integration |
| Default port range | High-numbered node port | Provider-managed listener ports |
| Cloud integration | Not required | Commonly integrated |
| Typical use | Testing and simple exposure | Production external services |

A LoadBalancer Service generally builds on NodePort and ClusterIP behavior, although implementations such as some cloud-provider integrations can use alternative traffic paths.

# 🗁 Practical Example

Create a NodePort Service for an application labeled `app: frontend`.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: frontend-nodeport
spec:
  type: NodePort

  selector:
    app: frontend

  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: 8080
      nodePort: 30080
```

Apply the configuration:

```bash
kubectl apply -f frontend-nodeport.yaml
```

Inspect the Service:

```bash
kubectl get service frontend-nodeport
```

Retrieve node addresses:

```bash
kubectl get nodes -o wide
```

Test connectivity:

```bash
curl http://NODE_IP:30080
```

Replace `NODE_IP` with a reachable Kubernetes node address.

The application must have at least one ready Pod matching the `app: frontend` selector and listening on port `8080`.

# 🗁 Best Practices

* Use NodePort primarily when direct node-level exposure is appropriate.
* Prefer an automatically allocated port unless a fixed port is required.
* Keep NodePort values within the cluster's configured allocation range.
* Restrict access through firewalls and network policies where applicable.
* Use `externalTrafficPolicy: Local` only when its source-IP and endpoint-locality behavior is understood.
* Monitor node availability and backend endpoint health.
* Avoid exposing administrative or sensitive applications unnecessarily.
* Prefer Ingress or Gateway API for HTTP routing requirements involving hostnames, paths, and TLS.
* Prefer LoadBalancer Services when a dedicated external load-balancing endpoint is required.

# 🗁 Key Takeaways

* NodePort exposes a Kubernetes Service through a port on cluster nodes.
* The default NodePort range is `30000–32767`.
* NodePort Services also receive a ClusterIP.
* Traffic is forwarded to ready backend endpoints selected by the Service.
* `externalTrafficPolicy` controls how external traffic reaches endpoints.
* Firewall rules and network routing determine whether external clients can reach the application.
* NodePort is useful for simple exposure and testing, while Ingress, Gateway API, and LoadBalancer Services address broader production networking requirements.
