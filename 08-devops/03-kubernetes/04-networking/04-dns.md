# Kubernetes DNS

Kubernetes DNS provides service discovery and name resolution inside a Kubernetes cluster.

It allows applications running in Pods to communicate with other workloads using DNS names instead of manually managing IP addresses.

When a Kubernetes Service is created, the cluster DNS system makes it discoverable through a DNS record. Applications can use the Service name to connect to the appropriate workload without knowing the individual Pod IP addresses.

Kubernetes DNS is essential for communication between microservices, service discovery, and internal application networking.

# 🗁 What Is Kubernetes DNS?

Kubernetes DNS is the cluster-level DNS system responsible for resolving names associated with Kubernetes resources.

It provides DNS records for:

* Services.
* Headless Services.
* Pod addresses, depending on DNS configuration.
* External DNS names through forwarding.
* Namespace-qualified service names.

For example, an application in one Pod can access a backend Service using:

```bash
curl http://backend
```

Instead of using a changing Pod IP address, the application uses a stable DNS name.

# 🗁 Kubernetes DNS Architecture

A typical Kubernetes cluster uses CoreDNS as its DNS server.

CoreDNS runs inside the cluster and provides DNS resolution for Kubernetes resources.

```mermaid
flowchart TD
    A["Application Pod"] --> B["DNS Resolver"]
    B --> C["CoreDNS Service"]
    C --> D["CoreDNS Pods"]
    D --> E["Kubernetes API"]
    D --> F["External DNS Servers"]
    E --> G["Service and Pod Records"]
    F --> H["External Domain Resolution"]
```

The main components are:

| Component | Responsibility |
|---|---|
| Application Pod | Requests DNS resolution |
| DNS Resolver | Sends DNS queries |
| CoreDNS Service | Provides a stable DNS endpoint |
| CoreDNS Pods | Process DNS queries |
| Kubernetes API | Supplies Kubernetes resource information |
| External DNS Servers | Resolve external domain names |

CoreDNS watches Kubernetes resources through the Kubernetes API and maintains the information needed to resolve their DNS records.

# 🗁 CoreDNS

CoreDNS is a flexible DNS server commonly deployed as the default cluster DNS implementation.

It provides:

* Kubernetes Service discovery.
* Namespace-aware DNS resolution.
* External DNS forwarding.
* DNS caching.
* DNS query processing through plugins.
* Configurable DNS behavior.

CoreDNS is typically deployed in the `kube-system` namespace.

Inspect CoreDNS Pods:

```bash
kubectl get pods -n kube-system -l k8s-app=kube-dns
```

Inspect the CoreDNS Service:

```bash
kubectl get service -n kube-system kube-dns
```

Inspect CoreDNS configuration:

```bash
kubectl get configmap coredns -n kube-system -o yaml
```

CoreDNS is usually exposed through a Service named `kube-dns`, even though the actual DNS implementation is CoreDNS.

# 🗁 Kubernetes DNS Service

Kubernetes normally creates a DNS Service in the `kube-system` namespace.

Inspect it:

```bash
kubectl get svc -n kube-system
```

Example output:

```text
NAME       TYPE        CLUSTER-IP      PORT(S)
kube-dns   ClusterIP   10.96.0.10      53/UDP,53/TCP
```

The ClusterIP provides a stable internal endpoint for DNS queries.

The actual IP address depends on the cluster's Service CIDR configuration.

# 🗁 DNS Configuration Inside Pods

Kubernetes normally configures Pods to use the cluster DNS Service.

Inspect a Pod's DNS configuration:

```bash
kubectl exec POD_NAME -- cat /etc/resolv.conf
```

Example:

```text
search default.svc.cluster.local svc.cluster.local cluster.local
nameserver 10.96.0.10
options ndots:5
```

Important fields:

| Field | Description |
|---|---|
| `search` | DNS search domains |
| `nameserver` | DNS server address |
| `options` | Resolver behavior |

The `nameserver` typically points to the cluster DNS Service.

The search domains allow applications to resolve shorter service names without specifying the complete DNS name.

# 🗁 Kubernetes DNS Domain

The default Kubernetes cluster DNS domain is:

```text
cluster.local
```

The complete domain can vary if the cluster was configured with a different DNS domain.

A Service in the `default` namespace named `backend` normally has this DNS name:

```text
backend.default.svc.cluster.local
```

The structure is:

```text
SERVICE_NAME.NAMESPACE.svc.CLUSTER_DOMAIN
```

| Segment | Meaning |
|---|---|
| `backend` | Service name |
| `default` | Namespace |
| `svc` | Service DNS category |
| `cluster.local` | Cluster DNS domain |

This fully qualified name is useful when applications communicate across namespaces.

# 🗁 Service DNS Records

Kubernetes automatically creates DNS records for Services.

Suppose a Service is named `backend` in the `default` namespace.

Its DNS name is:

```text
backend.default.svc.cluster.local
```

Applications in the same namespace can normally use:

```bash
curl http://backend
```

Applications in another namespace can use:

```bash
curl http://backend.default
```

The complete DNS name can be used from any namespace:

```bash
curl http://backend.default.svc.cluster.local
```

Service DNS records provide a stable way to locate workloads even when their underlying Pods are replaced.

# 🗁 Cross-Namespace DNS Resolution

Kubernetes namespaces provide logical separation for resources.

A Service in another namespace can still be accessed through its namespace-qualified DNS name.

Example:

```text
frontend namespace
    |
    v
backend.default.svc.cluster.local
```

If the frontend application runs in the `frontend` namespace, it can connect to the backend Service in the `default` namespace using:

```bash
curl http://backend.default.svc.cluster.local
```

This avoids ambiguity when multiple namespaces contain Services with the same name.

# 🗁 Short DNS Names

Kubernetes DNS search domains allow applications to use shorter names.

Assume a Pod runs in the `frontend` namespace.

The following names may resolve to the same Service:

```text
backend
backend.default
backend.default.svc
backend.default.svc.cluster.local
```

Their interpretation depends on the Pod's DNS search configuration.

Using fully qualified names is often preferable in cross-namespace configurations because it makes the destination explicit.

# 🗁 Headless Service DNS

A headless Service does not receive a ClusterIP.

It is created with:

```yaml
clusterIP: None
```

Unlike a regular Service, which generally resolves to a single virtual IP, a headless Service provides DNS records associated with its backing endpoints.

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
    - name: database
      port: 5432
      targetPort: 5432
```

Its DNS name is:

```text
database.default.svc.cluster.local
```

DNS queries can return the addresses of the individual backend Pods.

Headless Services are commonly used with StatefulSets because applications may need to discover individual replicas.

# 🗁 StatefulSet Pod DNS

StatefulSets provide stable network identities for Pods.

When a StatefulSet uses a headless Service, each Pod can receive a predictable DNS name.

For example:

```text
database-0.database.default.svc.cluster.local
database-1.database.default.svc.cluster.local
database-2.database.default.svc.cluster.local
```

The general structure is:

```text
POD_NAME.HEADLESS_SERVICE.NAMESPACE.svc.CLUSTER_DOMAIN
```

This is useful for distributed applications that require stable identities, including:

* Database clusters.
* Distributed caches.
* Message brokers.
* Stateful application clusters.

Example StatefulSet:

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: database

spec:
  serviceName: database
  replicas: 3

  selector:
    matchLabels:
      app: database

  template:
    metadata:
      labels:
        app: database

    spec:
      containers:
        - name: database
          image: postgres:17

          ports:
            - containerPort: 5432
              name: database
```

The StatefulSet's governing Service should be a headless Service named `database`.

# 🗁 Pod DNS Records

Kubernetes can also provide DNS records for Pods.

However, Pod DNS behavior depends on the DNS implementation and Pod DNS configuration.

A common Pod DNS format is:

```text
POD_IP_WITH_DASHES.NAMESPACE.pod.CLUSTER_DOMAIN
```

For example, a Pod with IP `10.244.1.15` in the `default` namespace may have a DNS name resembling:

```text
10-244-1-15.default.pod.cluster.local
```

Pod DNS records are less commonly used for application discovery than Service DNS records.

Services are generally preferred because Pod IP addresses can change when workloads are recreated.

# 🗁 External DNS Resolution

Kubernetes DNS can also resolve external domain names.

For example:

```bash
kubectl exec POD_NAME -- nslookup example.com
```

CoreDNS commonly forwards queries that are not handled by its Kubernetes plugin to upstream DNS resolvers.

A simplified CoreDNS configuration might look like:

```text
.:53 {
    errors
    health
    ready

    kubernetes cluster.local in-addr.arpa ip6.arpa {
        pods insecure
        fallthrough in-addr.arpa ip6.arpa
    }

    forward . /etc/resolv.conf
    cache 30
}
```

The `forward` plugin sends unmatched queries to upstream DNS servers.

The actual CoreDNS configuration may differ between cluster distributions.

# 🗁 DNS Search Domains and ndots

The `ndots` option controls how many dots a name must contain before the resolver initially treats it as an absolute name.

A common Kubernetes configuration is:

```text
options ndots:5
```

With this setting, a name containing fewer than five dots may be tried against configured search domains before being queried as an absolute name.

This can cause additional DNS queries when applications frequently access external domains.

For example:

```text
api.example.com
```

may be attempted against search domains before the resolver performs the absolute lookup.

This behavior can affect DNS query volume and application latency.

Applications with specialized DNS requirements may use a custom Pod DNS configuration, but changes should be tested carefully.

# 🗁 Pod DNS Policies

Kubernetes provides several DNS policies through the Pod specification.

**ClusterFirst**

```yaml
dnsPolicy: ClusterFirst
```

This is the default for most Pods.

DNS queries are directed to cluster DNS, with external queries typically forwarded to upstream resolvers.

**Default**

```yaml
dnsPolicy: Default
```

The Pod inherits DNS configuration from the node.

**ClusterFirstWithHostNet**

```yaml
dnsPolicy: ClusterFirstWithHostNet
hostNetwork: true
```

This allows host-networked Pods to use cluster DNS behavior.

**None**

```yaml
dnsPolicy: None
```

This disables automatic DNS configuration inheritance and requires explicit DNS settings.

# 🗁 Custom DNS Configuration

A Pod can define custom DNS servers, search domains, and resolver options.

Example:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: custom-dns-pod

spec:
  containers:
    - name: app
      image: nginx:alpine

  dnsPolicy: None

  dnsConfig:
    nameservers:
      - 192.168.1.10

    searches:
      - internal.example.com

    options:
      - name: ndots
        value: "2"
```

This configuration specifies:

* A custom DNS server.
* An additional DNS search domain.
* A custom `ndots` value.

When using `dnsPolicy: None`, provide the DNS settings required by the application.

# 🗁 DNS Resolution Flow

Consider a frontend Pod requesting:

```text
backend.default.svc.cluster.local
```

The resolution process generally works as follows:

1. The application requests DNS resolution.
2. The Pod's resolver reads `/etc/resolv.conf`.
3. The resolver sends a DNS query to the configured cluster DNS Service.
4. CoreDNS receives the query.
5. CoreDNS checks its Kubernetes records.
6. CoreDNS returns the matching Service address.
7. The application connects to the Service IP.
8. Kubernetes networking routes the connection to an appropriate backend endpoint.

```mermaid
sequenceDiagram
    participant App as Frontend Application
    participant Resolver as Pod DNS Resolver
    participant DNS as CoreDNS
    participant API as Kubernetes API
    participant Service as Backend Service

    App->>Resolver: Resolve backend.default.svc.cluster.local
    Resolver->>DNS: DNS Query
    DNS->>API: Read Service information
    API-->>DNS: Service metadata
    DNS-->>Resolver: Service IP address
    Resolver-->>App: Resolved address
    App->>Service: Connect to Service IP
```

CoreDNS normally maintains the necessary Kubernetes resource information through watches and caches rather than querying the API for every DNS request.

# 🗁 Testing Kubernetes DNS

DNS testing is important when troubleshooting application connectivity.

Create a temporary DNS testing Pod:

```bash
kubectl run dns-test \
  --image=busybox:1.36 \
  --restart=Never \
  -- sleep 3600
```

Check DNS configuration:

```bash
kubectl exec dns-test -- cat /etc/resolv.conf
```

Resolve a Service:

```bash
kubectl exec dns-test -- nslookup kubernetes.default
```

Resolve a specific Service:

```bash
kubectl exec dns-test -- nslookup backend.default.svc.cluster.local
```

Test a short Service name:

```bash
kubectl exec dns-test -- nslookup backend
```

Test external DNS:

```bash
kubectl exec dns-test -- nslookup example.com
```

Test HTTP connectivity:

```bash
kubectl exec dns-test -- wget -qO- http://backend:8080
```

Delete the testing Pod:

```bash
kubectl delete pod dns-test
```

The DNS test image must include the utilities being used. Some minimal images do not include `nslookup`, `curl`, or `wget`.

# 🗁 Inspecting DNS Resources

List CoreDNS Pods:

```bash
kubectl get pods -n kube-system -l k8s-app=kube-dns
```

Inspect the DNS Service:

```bash
kubectl get svc kube-dns -n kube-system
```

Inspect CoreDNS configuration:

```bash
kubectl get configmap coredns -n kube-system
```

Inspect DNS-related endpoints:

```bash
kubectl get endpointslice -n kube-system \
  -l kubernetes.io/service-name=kube-dns
```

Inspect Services:

```bash
kubectl get services -A
```

Inspect Pod DNS settings:

```bash
kubectl exec POD_NAME -- cat /etc/resolv.conf
```

# 🗁 CoreDNS Logs

CoreDNS logs can help identify DNS resolution problems.

Inspect CoreDNS Pods:

```bash
kubectl get pods -n kube-system -l k8s-app=kube-dns
```

View logs:

```bash
kubectl logs -n kube-system \
  -l k8s-app=kube-dns
```

Follow logs:

```bash
kubectl logs -n kube-system \
  -l k8s-app=kube-dns \
  --follow
```

If DNS query logging is enabled in the CoreDNS configuration, logs may include individual DNS requests.

Query logging is not necessarily enabled by default.

# 🗁 CoreDNS Configuration

CoreDNS behavior is controlled through its Corefile, commonly stored in a ConfigMap named `coredns`.

Inspect the configuration:

```bash
kubectl get configmap coredns \
  -n kube-system \
  -o yaml
```

Common CoreDNS plugins include:

| Plugin | Purpose |
|---|---|
| `kubernetes` | Resolves Kubernetes resource names |
| `forward` | Forwards DNS queries |
| `cache` | Caches DNS responses |
| `errors` | Reports processing errors |
| `health` | Exposes health information |
| `ready` | Reports readiness |
| `log` | Logs DNS queries |
| `reload` | Reloads configuration changes |

Example:

```text
.:53 {
    errors
    health
    ready
    kubernetes cluster.local
    forward . /etc/resolv.conf
    cache 30
}
```

This configuration:

* Listens on port `53`.
* Reports DNS errors.
* Exposes health and readiness endpoints.
* Resolves Kubernetes DNS records.
* Forwards unmatched queries.
* Caches DNS responses.

CoreDNS configuration changes should be validated before applying them to production clusters.

# 🗁 Kubernetes DNS Troubleshooting

DNS failures can result from several different problems.

**1. Verify CoreDNS Pods**

```bash
kubectl get pods -n kube-system
```

Check whether CoreDNS Pods are running and ready.

**2. Verify the DNS Service**

```bash
kubectl get svc kube-dns -n kube-system
```

Confirm that the DNS Service exists and has a ClusterIP.

**3. Verify DNS Endpoints**

```bash
kubectl get endpointslice -n kube-system \
  -l kubernetes.io/service-name=kube-dns
```

Check that DNS endpoints are available.

**4. Inspect Pod DNS Configuration**

```bash
kubectl exec POD_NAME -- cat /etc/resolv.conf
```

Verify the configured nameserver and search domains.

**5. Test Internal DNS**

```bash
kubectl exec POD_NAME -- nslookup kubernetes.default
```

If internal DNS fails, investigate CoreDNS and cluster networking.

**6. Test External DNS**

```bash
kubectl exec POD_NAME -- nslookup example.com
```

If internal resolution works but external resolution fails, inspect upstream DNS forwarding and network connectivity.

**7. Check NetworkPolicies**

Verify that egress policies permit DNS traffic over UDP and TCP port `53` to the actual DNS endpoint.

**8. Inspect CoreDNS Logs**

```bash
kubectl logs -n kube-system \
  -l k8s-app=kube-dns
```

Look for errors related to API connectivity, forwarding, or DNS processing.

**9. Verify Service Configuration**

```bash
kubectl get svc -A
```

Confirm that the requested Service exists and that its DNS name uses the correct namespace.

**10. Check Service Endpoints**

```bash
kubectl get endpointslices -A
```

A successful DNS lookup does not guarantee that the destination Service has healthy backend endpoints.

# 🗁 Common Kubernetes DNS Problems

| Problem | Possible Cause |
|---|---|
| Service name does not resolve | Incorrect name or namespace |
| External domain fails | Upstream DNS forwarding issue |
| DNS queries time out | CoreDNS or networking problem |
| DNS works in one namespace only | Incorrect search name or policy |
| Service resolves but connection fails | Service or backend endpoint issue |
| DNS fails after NetworkPolicy changes | DNS egress traffic blocked |
| Intermittent DNS failures | DNS resource pressure or networking instability |
| Headless Service returns no records | No ready matching endpoints or DNS configuration |

# 🗁 DNS and NetworkPolicy Integration

NetworkPolicies can affect DNS resolution by restricting outbound traffic from Pods.

When an egress default-deny policy is applied, applications may no longer reach cluster DNS.

A policy should permit DNS traffic to the actual DNS Pods or DNS endpoint.

Example:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns
spec:
  podSelector:
    matchLabels:
      app: backend

  policyTypes:
    - Egress

  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system

          podSelector:
            matchLabels:
              k8s-app: kube-dns

      ports:
        - protocol: UDP
          port: 53

        - protocol: TCP
          port: 53
```

The selectors must match the actual DNS deployment, and the networking implementation must enforce the policy.

# 🗁 DNS Best Practices

* Use Kubernetes Service names instead of hardcoded Pod IP addresses.
* Use namespace-qualified DNS names for cross-namespace communication.
* Use fully qualified DNS names when explicit resolution is important.
* Use headless Services for workloads requiring individual Pod discovery.
* Use StatefulSets for workloads requiring stable Pod identities.
* Monitor CoreDNS resource consumption and availability.
* Verify DNS behavior after applying egress NetworkPolicies.
* Keep CoreDNS configuration changes controlled and tested.
* Investigate DNS failures separately from Service connectivity failures.
* Avoid unnecessary custom DNS configurations.
* Understand DNS caching and search-domain behavior.
* Ensure upstream DNS forwarding is configured correctly.

# 🗁 Key Takeaways

* Kubernetes DNS provides service discovery and name resolution inside a cluster.
* CoreDNS is the commonly used cluster DNS implementation.
* Services receive DNS records that provide stable application endpoints.
* Fully qualified Service names follow the `SERVICE.NAMESPACE.svc.CLUSTER_DOMAIN` structure.
* Headless Services resolve to individual endpoint addresses rather than a single ClusterIP.
* StatefulSets can provide predictable DNS identities for individual Pods.
* Pod DNS policies control how DNS configuration is assigned.
* CoreDNS forwards external queries to upstream resolvers.
* NetworkPolicies can block DNS if egress traffic is not explicitly permitted.
* Successful DNS resolution does not guarantee successful application connectivity.
