# Kubernetes Service Discovery

Service discovery is the mechanism through which applications locate and communicate with other services running inside a Kubernetes cluster.

In a distributed application, Pods are frequently created, deleted, restarted, and rescheduled. Their IP addresses can change during these operations. Applications therefore need a stable way to locate other workloads without depending on individual Pod IP addresses.

Kubernetes provides service discovery through Services and its integrated DNS system.

Instead of communicating directly with individual Pods, applications can use stable Service names.

# 🗁 Why Service Discovery Is Important

Consider an application consisting of three components:

* Frontend application.
* Backend API.
* PostgreSQL database.

The frontend needs to communicate with the backend, and the backend needs to communicate with PostgreSQL.

If applications use Pod IP addresses directly, they must be updated whenever a Pod is replaced or receives a new IP address.

This creates unnecessary operational complexity.

Kubernetes solves this problem by providing stable Service identities.

```mermaid
flowchart TD
    A["Frontend Pod"] -->|"backend-service"| B["Backend Service"]
    B --> C["Backend Pod 1"]
    B --> D["Backend Pod 2"]
    C --> E["Database Service"]
    D --> E
    E --> F["PostgreSQL Pod"]
```

The frontend communicates with `backend-service` rather than depending on individual backend Pod addresses.

Kubernetes handles endpoint discovery and traffic routing.

# 🗁 Kubernetes DNS

Kubernetes normally provides cluster DNS through a DNS implementation such as CoreDNS.

CoreDNS watches Kubernetes resources and provides DNS records for Services and other supported cluster objects.

When a Service is created, Kubernetes DNS makes it discoverable through a DNS name.

For example, consider a Service named:

```text
backend-service
```

Applications in the same namespace can normally access it using:

```text
http://backend-service
```

A fully qualified Service DNS name follows this structure:

```text
SERVICE_NAME.NAMESPACE.svc.CLUSTER_DOMAIN
```

For example:

```text
backend-service.default.svc.cluster.local
```

The components are:

| Component | Description |
|---|---|
| `backend-service` | Service name |
| `default` | Kubernetes namespace |
| `svc` | Indicates a Service DNS record |
| `cluster.local` | Default cluster DNS domain |

The cluster domain can be customized during cluster installation.

# 🗁 Service Discovery Through ClusterIP

A ClusterIP Service provides a stable virtual IP address and DNS name.

Create a Service:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: backend-service
  namespace: default
spec:
  type: ClusterIP

  selector:
    app: backend

  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: 8080
```

Apply the configuration:

```bash
kubectl apply -f backend-service.yaml
```

Inspect the Service:

```bash
kubectl get service backend-service
```

Example:

```text
NAME              TYPE        CLUSTER-IP      PORT(S)
backend-service   ClusterIP   10.96.120.15   80/TCP
```

Applications in the same namespace can communicate with the backend using:

```bash
curl http://backend-service
```

Applications in another namespace can use:

```bash
curl http://backend-service.default
```

Or use the fully qualified DNS name:

```bash
curl http://backend-service.default.svc.cluster.local
```

# 🗁 Service Discovery Across Namespaces

Kubernetes namespaces provide logical separation between resources.

A Service can be discovered from another namespace by including its namespace in the DNS name.

Suppose the cluster contains:

```text
Namespace: frontend
  frontend-pod

Namespace: backend
  backend-service
```

The frontend application can communicate with the backend using:

```text
http://backend-service.backend.svc.cluster.local
```

The shorter name:

```text
backend-service.backend
```

may also work because Kubernetes Pods normally receive namespace-specific DNS search domains.

However, the fully qualified name is more explicit and avoids ambiguity.

```mermaid
flowchart TD
    A["Frontend Namespace"] --> B["Frontend Pod"]
    B -->|"backend-service.backend.svc.cluster.local"| C["Cluster DNS"]
    C --> D["Backend Service"]
    D --> E["Backend Namespace"]
    E --> F["Backend Pods"]
```

# 🗁 DNS Search Domains

Kubernetes normally configures Pod DNS settings with search domains.

A typical Pod `/etc/resolv.conf` may contain:

```text
search frontend.svc.cluster.local svc.cluster.local cluster.local
nameserver 10.96.0.10
options ndots:5
```

The actual DNS server address and search configuration depend on the cluster.

These search domains allow applications to use shorter names.

For example, a Pod in the `frontend` namespace can resolve:

```text
backend-service.backend
```

Without writing the complete DNS name.

Inspect the DNS configuration inside a Pod:

```bash
kubectl exec -it frontend-pod -- cat /etc/resolv.conf
```

# 🗁 DNS Records for Different Service Types

Kubernetes creates different DNS records depending on the Service configuration.

| Service Type | DNS Behavior |
|---|---|
| ClusterIP | Resolves to the Service ClusterIP |
| NodePort | Resolves to the Service ClusterIP |
| LoadBalancer | Resolves to the Service ClusterIP; external DNS may also resolve to its external endpoint |
| Headless Service | Resolves to the IP addresses of eligible backend endpoints |

For ordinary Services, DNS provides a stable name that resolves to the Service virtual IP.

The Kubernetes networking implementation then routes traffic to the selected endpoints.

# 🗁 Headless Services

A headless Service is a Service without a ClusterIP.

It is created by setting:

```yaml
clusterIP: None
```

Example:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: database-headless
spec:
  clusterIP: None

  selector:
    app: database

  ports:
    - name: postgres
      port: 5432
      targetPort: 5432
```

Apply the configuration:

```bash
kubectl apply -f database-headless.yaml
```

Unlike a normal ClusterIP Service, a headless Service does not provide a virtual IP for load balancing.

Instead, DNS can return the IP addresses of its eligible backend endpoints.

This is useful when applications need to discover individual Pods, such as distributed databases and StatefulSet workloads.

```mermaid
flowchart TD
    A["Application Pod"] --> B["database-headless"]
    B --> C["Cluster DNS"]
    C --> D["Database Pod 1 IP"]
    C --> E["Database Pod 2 IP"]
    C --> F["Database Pod 3 IP"]
```

# 🗁 Headless Service with StatefulSet

Headless Services are commonly used with StatefulSets because StatefulSets provide stable Pod identities.

Example:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: database
spec:
  clusterIP: None

  selector:
    app: database

  ports:
    - name: postgres
      port: 5432
      targetPort: 5432
```

A StatefulSet using this Service may create Pods with predictable names:

```text
database-0
database-1
database-2
```

Their DNS names follow this pattern:

```text
POD_NAME.SERVICE_NAME.NAMESPACE.svc.CLUSTER_DOMAIN
```

For example:

```text
database-0.database.default.svc.cluster.local
database-1.database.default.svc.cluster.local
database-2.database.default.svc.cluster.local
```

This allows distributed applications to discover individual StatefulSet members.

# 🗁 Pod DNS Records

Kubernetes can also provide DNS records for individual Pods.

For a Pod with a hostname and subdomain configured, DNS records can be created when the Pod belongs to a matching headless Service.

Example:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: database-0
  labels:
    app: database
spec:
  hostname: database-0
  subdomain: database
  containers:
    - name: postgres
      image: postgres:17
      ports:
        - containerPort: 5432
```

When the corresponding headless Service named `database` exists in the same namespace, the Pod can have a DNS identity such as:

```text
database-0.database.default.svc.cluster.local
```

Pod DNS behavior depends on the Pod configuration and DNS policy.

# 🗁 Environment Variables for Service Discovery

Kubernetes can expose Service information to newly created containers through environment variables.

For example, a Service named `backend-service` may provide variables such as:

```text
BACKEND_SERVICE_SERVICE_HOST
BACKEND_SERVICE_SERVICE_PORT
```

The exact variables depend on the Service configuration.

Inspect environment variables:

```bash
kubectl exec -it frontend-pod -- env
```

However, environment-variable-based discovery has limitations:

* Variables are populated when a container starts.
* Services created after the Pod starts are not automatically added to that container's environment.
* Applications may need to restart to receive updated values.

For most modern Kubernetes applications, DNS-based discovery is generally preferable.

# 🗁 Discovering Services with DNS Tools

You can test DNS resolution from inside a Pod.

Start a temporary debugging Pod:

```bash
kubectl run dns-test \
  --image=busybox:1.36 \
  --restart=Never \
  -- sleep 3600
```

Check whether the Service resolves:

```bash
kubectl exec dns-test -- nslookup backend-service
```

Resolve the fully qualified DNS name:

```bash
kubectl exec dns-test -- \
  nslookup backend-service.default.svc.cluster.local
```

Inspect DNS records using `nslookup`, `dig`, or other available DNS utilities.

If the debugging image does not contain the required utility, use an image that provides it.

Delete the temporary Pod:

```bash
kubectl delete pod dns-test
```

# 🗁 CoreDNS

CoreDNS is the standard DNS implementation in many Kubernetes clusters.

Its responsibilities commonly include:

* Resolving Kubernetes Service names.
* Resolving supported Pod DNS names.
* Watching Kubernetes API resources.
* Forwarding external DNS queries.
* Supporting DNS-based service discovery.
* Caching DNS responses where configured.

Inspect CoreDNS Pods:

```bash
kubectl get pods -n kube-system -l k8s-app=kube-dns
```

Inspect its Service:

```bash
kubectl get service -n kube-system kube-dns
```

Inspect CoreDNS configuration:

```bash
kubectl get configmap coredns -n kube-system -o yaml
```

Inspect CoreDNS logs:

```bash
kubectl logs -n kube-system \
  -l k8s-app=kube-dns
```

The exact labels, deployment names, and configuration depend on the cluster distribution.

# 🗁 CoreDNS Configuration

A common CoreDNS configuration uses a Corefile similar to:

```text
.:53 {
    errors
    health
    ready

    kubernetes cluster.local in-addr.arpa ip6.arpa {
        pods insecure
        fallthrough in-addr.arpa ip6.arpa
    }

    prometheus :9153
    forward . /etc/resolv.conf
    cache 30
    loop
    reload
    loadbalance
}
```

Important directives include:

| Directive | Purpose |
|---|---|
| `errors` | Logs DNS processing errors |
| `health` | Enables health checking |
| `ready` | Reports readiness |
| `kubernetes` | Enables Kubernetes DNS integration |
| `forward` | Forwards queries to upstream DNS servers |
| `cache` | Enables DNS response caching |
| `loop` | Detects forwarding loops |
| `reload` | Reloads configuration changes |
| `loadbalance` | Helps distribute DNS response ordering |

This is an illustrative configuration. Actual CoreDNS configuration should be inspected before making changes.

# 🗁 Service Discovery and Network Policies

Service discovery and network connectivity are separate concerns.

A Pod may successfully resolve a Service DNS name but still be unable to connect to its backend.

For example:

```text
DNS Resolution: Successful
Network Connection: Blocked
```

NetworkPolicies can restrict traffic between Pods when the cluster networking implementation supports and enforces them.

A successful DNS lookup does not prove that the application is reachable.

Troubleshooting should therefore verify both DNS resolution and network connectivity.

# 🗁 Service Discovery Best Practices

* Use Kubernetes Services instead of hardcoding Pod IP addresses.
* Prefer DNS-based discovery for application-to-application communication.
* Use fully qualified DNS names when cross-namespace clarity is important.
* Use headless Services when applications need individual Pod discovery.
* Use StatefulSets for workloads requiring stable Pod identities.
* Avoid relying on Service environment variables for dynamic discovery.
* Monitor CoreDNS availability and performance.
* Verify network connectivity separately from DNS resolution.
* Apply NetworkPolicies to control permitted communication.
* Avoid unnecessary modifications to CoreDNS configuration.

# 🗁 Common Service Discovery Problems

| Problem | Possible Cause |
|---|---|
| Service name does not resolve | DNS configuration or CoreDNS failure |
| DNS resolves to an unexpected IP | Wrong Service or namespace |
| Service resolves but connection fails | NetworkPolicy, firewall, or routing issue |
| No backend endpoints | Selector mismatch or unready Pods |
| External domain does not resolve | Upstream DNS forwarding problem |
| Headless Service returns no addresses | No eligible endpoints or DNS publication settings |
| Cross-namespace lookup fails | Incorrect namespace or DNS name |

# 🗁 Key Takeaways

* Kubernetes Service discovery allows workloads to locate other workloads without relying on Pod IP addresses.
* Kubernetes DNS is commonly provided by CoreDNS.
* A normal Service receives a stable DNS name that resolves to its ClusterIP.
* Cross-namespace communication uses namespace-qualified Service names.
* Headless Services return endpoint addresses instead of a ClusterIP.
* StatefulSets and headless Services work together to provide stable Pod identities.
* Environment variables can expose Service information, but DNS is generally more flexible.
* DNS resolution and network connectivity must be tested independently.
