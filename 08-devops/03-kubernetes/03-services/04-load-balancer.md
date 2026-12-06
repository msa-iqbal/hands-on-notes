# LoadBalancer Services

A LoadBalancer Service is a Kubernetes Service type that exposes an application through an external load balancer. It provides an externally accessible endpoint, allowing clients outside the cluster to communicate with workloads running inside Kubernetes.

Unlike NodePort, which exposes applications through node IP addresses and high-numbered ports, LoadBalancer integrates with supported infrastructure to provision an external load-balancing endpoint.

It is commonly used to expose production applications, APIs, and other services that require stable external access.

# 🗁 How LoadBalancer Works

When a LoadBalancer Service is created, Kubernetes requests an external load balancer through the cluster's infrastructure integration.

The general traffic flow is:

```mermaid
flowchart TD
    A["External Client"] --> B["External Load Balancer"]
    B --> C["Kubernetes Service"]
    C --> D["Service Routing"]
    D --> E["Pod 1"]
    D --> F["Pod 2"]
    D --> G["Pod 3"]
```

The main components are:

* **External Load Balancer:** Receives traffic from external clients.
* **Service:** Provides a stable Kubernetes endpoint and selects backend Pods.
* **ClusterIP:** Provides internal cluster access to the Service.
* **Backend Pods:** Run the application and process incoming requests.

The actual implementation depends on the cloud provider, load-balancer controller, and cluster networking architecture.

# 🗁 Creating a LoadBalancer Service

Create a file named `load-balancer-service.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-loadbalancer
  labels:
    app: web
spec:
  type: LoadBalancer

  selector:
    app: web

  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: 8080
```

Apply the configuration:

```bash
kubectl apply -f load-balancer-service.yaml
```

Inspect the Service:

```bash
kubectl get services
```

Example output:

```text
NAME                TYPE           CLUSTER-IP      EXTERNAL-IP      PORT(S)
web-loadbalancer   LoadBalancer   10.96.120.15    203.0.113.10     80:31245/TCP
```

The output indicates:

* Service type: `LoadBalancer`
* ClusterIP: `10.96.120.15`
* External IP: `203.0.113.10`
* Service port: `80`
* NodePort: `31245`

The external address is assigned by the infrastructure integration. The example address is reserved for documentation and is not a real endpoint.

# 🗁 Understanding LoadBalancer Configuration

The most important fields are:

| Field | Description |
|---|---|
| `type` | Defines the Service as `LoadBalancer` |
| `selector` | Selects backend Pods |
| `port` | Port exposed by the Service |
| `targetPort` | Port on backend containers |
| `protocol` | Network protocol, usually TCP or UDP |
| `loadBalancerIP` | Optional legacy request for a specific IP; support is implementation-dependent |
| `externalTrafficPolicy` | Controls how externally received traffic reaches backend endpoints |

A LoadBalancer Service normally receives a ClusterIP and may also allocate a NodePort, depending on the implementation and configuration.

# 🗁 Accessing a LoadBalancer Service

Retrieve the Service details:

```bash
kubectl get service web-loadbalancer
```

Inspect the external address:

```bash
kubectl get service web-loadbalancer \
  -o jsonpath='{.status.loadBalancer.ingress}'
```

Once the load balancer has been provisioned, access the application using its external IP or hostname:

```bash
curl http://EXTERNAL_ADDRESS
```

Replace `EXTERNAL_ADDRESS` with the actual address assigned to the Service.

For HTTP applications, the external load balancer can also be configured to receive traffic on port `80` or `443`.

# 🗁 External IP Provisioning

An external IP is not automatically available in every Kubernetes environment.

The provisioning process depends on the infrastructure.

**Cloud Kubernetes clusters**

Cloud integrations commonly provision managed load balancers through provider APIs.

Examples include:

* Amazon Web Services Elastic Load Balancing.
* Google Cloud Load Balancing.
* Azure Load Balancer.

**On-premises Kubernetes clusters**

Bare-metal and private infrastructure environments may require additional components, such as:

* MetalLB.
* An external hardware load balancer.
* A third-party load-balancer controller.

Without a compatible load-balancer implementation, the Service may remain in a pending state.

Inspect its status:

```bash
kubectl get services
```

Example:

```text
NAME                TYPE           CLUSTER-IP      EXTERNAL-IP   PORT(S)
web-loadbalancer   LoadBalancer   10.96.120.15    <pending>     80:31245/TCP
```

The `<pending>` value means Kubernetes has not yet received an external address from the load-balancer implementation.

# 🗁 LoadBalancer and NodePort Relationship

A LoadBalancer Service commonly builds on the functionality of ClusterIP and NodePort.

The typical relationship is:

```mermaid
flowchart TD
    A["External Client"] --> B["External Load Balancer"]
    B --> C["Node IP : NodePort"]
    C --> D["Kubernetes Service"]
    D --> E["ClusterIP"]
    E --> F["Backend Pod"]
```

This is a conceptual traffic path. Some implementations route traffic directly to Pod IPs and do not use NodePort as the actual data path.

The `allocateLoadBalancerNodePorts` field controls whether NodePorts are allocated for a LoadBalancer Service:

```yaml
spec:
  type: LoadBalancer
  allocateLoadBalancerNodePorts: false
```

This setting is useful with load-balancer implementations that route directly to Pods. It should only be disabled when the chosen implementation supports that traffic model.

# 🗁 External Traffic Policy

LoadBalancer Services support `externalTrafficPolicy`.

**Cluster policy**

```yaml
spec:
  type: LoadBalancer
  externalTrafficPolicy: Cluster
```

With `Cluster`, traffic can be forwarded to endpoints on any eligible node. This provides broad endpoint availability but may involve cross-node forwarding and source NAT.

**Local policy**

```yaml
spec:
  type: LoadBalancer
  externalTrafficPolicy: Local
```

With `Local`, externally received traffic is directed only to endpoints local to the receiving node.

This can preserve the original client source IP, depending on the implementation. However, traffic distribution must account for which nodes have local endpoints.

Some cloud integrations also configure health checks to determine which nodes should receive traffic.

# 🗁 LoadBalancer with a Specific Port

A Service can expose multiple ports through one external load balancer.

Example:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: application-loadbalancer
spec:
  type: LoadBalancer

  selector:
    app: application

  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: 8080

    - name: https
      protocol: TCP
      port: 443
      targetPort: 8443
```

This configuration exposes HTTP and HTTPS through the same Service.

The application must listen on the corresponding container ports. TLS termination may occur at the external load balancer, an Ingress controller, a Gateway, or the application itself.

# 🗁 LoadBalancer Annotations

Cloud providers and load-balancer controllers often support annotations for infrastructure-specific configuration.

For example, a provider may use annotations to configure:

* Internal or external load balancers.
* Network load-balancer types.
* Health-check behavior.
* Subnet selection.
* Firewall rules.
* Load-balancer schemes.

Example of a provider-specific annotation pattern:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: internal-loadbalancer
  annotations:
    example.com/load-balancer-scheme: internal
spec:
  type: LoadBalancer
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 8080
```

The annotation above is illustrative, not a universal Kubernetes annotation. Always use the documentation for the actual cloud provider or controller.

# 🗁 Internal LoadBalancer Services

Some environments support internal load balancers that are reachable only from private networks.

This is useful for applications that should not be publicly accessible.

A provider-specific annotation or configuration field usually controls whether the load balancer is internal.

Example:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: internal-api
  annotations:
    example.com/load-balancer-scheme: internal
spec:
  type: LoadBalancer

  selector:
    app: api

  ports:
    - port: 80
      targetPort: 8080
```

The exact configuration depends on the infrastructure integration.

# 🗁 Managing LoadBalancer Services

List Services:

```bash
kubectl get services
```

Inspect a specific Service:

```bash
kubectl describe service web-loadbalancer
```

Retrieve its YAML configuration:

```bash
kubectl get service web-loadbalancer -o yaml
```

Watch external IP provisioning:

```bash
kubectl get service web-loadbalancer --watch
```

Inspect Service events:

```bash
kubectl get events --sort-by='.lastTimestamp'
```

Delete the Service:

```bash
kubectl delete service web-loadbalancer
```

Deleting a LoadBalancer Service may also trigger deletion of the external infrastructure resource managed by the controller.

# 🗁 LoadBalancer Troubleshooting

If an application is inaccessible through its external endpoint, investigate the provisioning process and traffic path.

**1. Check Service status**

```bash
kubectl get service web-loadbalancer
```

Confirm that the external IP or hostname has been assigned.

**2. Inspect Service events**

```bash
kubectl describe service web-loadbalancer
```

Look for provisioning errors, permission problems, unsupported configurations, or provider API failures.

**3. Verify backend Pods**

```bash
kubectl get pods -l app=web
```

Ensure that the Pods are running and ready.

**4. Verify Service endpoints**

```bash
kubectl get endpoints web-loadbalancer
```

For newer Kubernetes workflows:

```bash
kubectl get endpointslices \
  -l kubernetes.io/service-name=web-loadbalancer
```

No endpoints usually indicates a selector mismatch, unready Pods, or another endpoint-discovery problem.

**5. Verify application ports**

Check that the application listens on the configured `targetPort`.

**6. Check load-balancer health**

Inspect provider-specific health checks and backend target status.

**7. Check firewall and network rules**

Verify that the external load balancer can reach its backend targets and that clients can reach the external listener.

**8. Inspect controller logs**

If using a separate load-balancer controller, inspect its Pods and logs:

```bash
kubectl get pods -A
```

```bash
kubectl logs -n NAMESPACE CONTROLLER_POD
```

Replace the placeholders with the actual namespace and controller Pod name.

# 🗁 NodePort vs LoadBalancer

| Feature | NodePort | LoadBalancer |
|---|---|---|
| External access | Through node IP and port | Through external endpoint |
| ClusterIP | Yes | Normally yes |
| NodePort | Yes | Commonly allocated |
| External load balancer | Not required | Provisioned when supported |
| Stable external endpoint | Requires node addressing or additional infrastructure | Usually provided |
| Cloud integration | Not required | Commonly required |
| Typical use | Testing and simple exposure | External application access |

# 🗁 LoadBalancer vs Ingress

LoadBalancer and Ingress solve related but different networking problems.

| Feature | LoadBalancer Service | Ingress |
|---|---|---|
| Kubernetes resource | Service | Ingress |
| Primary purpose | Expose a Service externally | Manage HTTP and HTTPS routing |
| Host-based routing | Not inherently provided | Supported by Ingress rules |
| Path-based routing | Not inherently provided | Supported by Ingress rules |
| TLS termination | Depends on implementation | Commonly supported by controller |
| Controller requirement | Infrastructure integration | Ingress controller |
| Typical use | External network endpoint | HTTP application routing |

An Ingress resource does not independently provision an external load balancer. It requires an Ingress controller, which is commonly exposed through a LoadBalancer Service.

# 🗁 LoadBalancer Advantages

* Provides a dedicated external endpoint.
* Integrates with cloud-provider load-balancing infrastructure.
* Supports external access without requiring clients to select individual node addresses.
* Can distribute traffic across multiple backend Pods.
* Supports TCP and UDP Services where the implementation allows them.
* Can provide health checking and infrastructure-level availability features.
* Simplifies external access to production applications.

# 🗁 LoadBalancer Limitations

* Requires a compatible load-balancer implementation.
* May create additional infrastructure costs.
* Provisioning depends on provider APIs and permissions.
* Provider-specific configuration can reduce portability.
* Does not inherently provide HTTP host-based or path-based routing.
* TLS termination and certificate management require additional configuration.
* A separate load balancer for every Service may be inefficient when many HTTP applications need external access.

# 🗁 Best Practices

* Use LoadBalancer Services when an application needs a dedicated external endpoint.
* Verify that the cluster supports external load-balancer provisioning.
* Prefer internal load balancers for private applications.
* Restrict access using appropriate firewall and network controls.
* Configure health checks and backend readiness appropriately.
* Monitor external load-balancer health and backend connectivity.
* Use Ingress or Gateway API when multiple applications need shared HTTP routing.
* Understand provider-specific annotations and implementation behavior.
* Avoid disabling NodePort allocation unless the load-balancer implementation supports an alternative traffic path.
* Plan for load-balancer cost, availability, and lifecycle management.

# 🗁 Key Takeaways

* A LoadBalancer Service exposes an application through an external load-balancing endpoint.
* Kubernetes requests the external load balancer through an infrastructure integration.
* The Service normally receives a ClusterIP and may also allocate NodePorts.
* External IP provisioning requires a compatible cloud integration or load-balancer controller.
* `externalTrafficPolicy` controls how external traffic reaches backend endpoints.
* LoadBalancer Services are useful for dedicated external application access.
* Ingress and Gateway API provide higher-level routing capabilities for HTTP and HTTPS workloads.
