# Kubernetes Service Debugging

Kubernetes Services provide stable network endpoints for accessing Pods. They decouple application clients from individual Pod IP addresses, allowing workloads to communicate even when Pods are recreated, replaced, or scaled.

Service debugging involves identifying and resolving problems with Service configuration, selectors, endpoints, DNS resolution, networking, and traffic routing.

This document covers common Service failures, diagnostic commands, EndpointSlices, DNS troubleshooting, connectivity testing, and practical debugging workflows.

# 🗁 Understanding Kubernetes Service Architecture

A Kubernetes Service exposes a logical group of Pods through a stable network endpoint.

A Service typically selects Pods using labels and routes traffic to eligible endpoints.

```mermaid
flowchart TD
    A["Client Application"] --> B["Kubernetes Service"]
    B --> C["Service Virtual IP"]
    C --> D["Service Routing"]
    D --> E["Pod 1"]
    D --> F["Pod 2"]
    D --> G["Pod 3"]
    E --> H["Application Container"]
    F --> I["Application Container"]
    G --> J["Application Container"]
```

The main components involved in Service networking are:

| Component | Responsibility |
|---|---|
| Service | Provides a stable network endpoint |
| Selector | Identifies matching Pods |
| EndpointSlice | Tracks backend network endpoints |
| kube-proxy | Implements Service forwarding rules in clusters using kube-proxy |
| CNI plugin | Provides Pod networking |
| CoreDNS | Provides cluster DNS resolution |

Some Kubernetes networking implementations use alternatives to kube-proxy, so the exact traffic path depends on the cluster's networking architecture.

# 🗁 Understanding Service Types

Kubernetes supports several Service types.

| Service Type | Purpose |
|---|---|
| `ClusterIP` | Exposes an application inside the cluster |
| `NodePort` | Exposes a Service through a port on each node |
| `LoadBalancer` | Integrates with an external load balancer |
| `ExternalName` | Maps a Service name to an external DNS name |

The Service type determines how clients can access the application.

# 🗁 Listing Services

List Services in the current namespace:

```bash
kubectl get services
```

List Services across all namespaces:

```bash
kubectl get services --all-namespaces
```

List Services in a specific namespace:

```bash
kubectl get services -n production
```

Display additional details:

```bash
kubectl get services -o wide
```

Short form:

```bash
kubectl get svc
```

Inspect a specific Service:

```bash
kubectl describe service web-service
```

These commands help identify the Service type, ClusterIP, exposed ports, selectors, and events.

# 🗁 Inspecting Service Configuration

Use `kubectl describe service` to inspect Service configuration.

```bash
kubectl describe service web-service \
  --namespace production
```

Important fields include:

| Field | Description |
|---|---|
| Name | Service name |
| Namespace | Namespace containing the Service |
| Type | Service exposure type |
| ClusterIP | Internal virtual IP |
| Ports | Service ports |
| TargetPort | Backend Pod port |
| NodePort | Node-level port, when applicable |
| Selector | Pod labels used for selection |
| Endpoints | Backend addresses |
| Events | Recent Service-related events |

Inspect the complete Service manifest:

```bash
kubectl get service web-service \
  --namespace production \
  -o yaml
```

# 🗁 Understanding Service Selectors

A Service selector determines which Pods become its backends.

Example Service:

```yaml
apiVersion: v1
kind: Service

metadata:
  name: web-service

spec:
  selector:
    app: web

  ports:
    - name: http
      port: 80
      targetPort: 8080

  type: ClusterIP
```

Example matching Pod labels:

```yaml
metadata:
  labels:
    app: web
```

If the Service selector does not match any Pod labels, the Service will not have matching backend endpoints.

Inspect the Service selector:

```bash
kubectl get service web-service \
  -o jsonpath='{.spec.selector}'
```

Inspect Pod labels:

```bash
kubectl get pods --show-labels
```

Filter matching Pods:

```bash
kubectl get pods -l app=web
```

Compare the selector and Pod labels carefully.

# 🗁 Debugging Services Without Endpoints

A Service with no backend endpoints cannot forward traffic to application Pods through those endpoints.

Inspect the Service:

```bash
kubectl describe service web-service
```

Inspect EndpointSlices:

```bash
kubectl get endpointslices
```

Inspect EndpointSlices belonging to a Service:

```bash
kubectl get endpointslices \
  -l kubernetes.io/service-name=web-service
```

Inspect legacy Endpoints:

```bash
kubectl get endpoints web-service
```

Common causes of missing endpoints include:

* Incorrect Service selector.
* No matching Pods.
* Pods are not ready.
* Pods are terminating.
* EndpointSlice controller problems.
* Incorrect namespace assumptions.

Check matching Pods:

```bash
kubectl get pods -l app=web \
  --namespace production
```

Check readiness:

```bash
kubectl get pods \
  --namespace production
```

A Pod that does not satisfy the Service's endpoint eligibility requirements may not receive normal Service traffic.

# 🗁 Understanding EndpointSlices

EndpointSlices represent the network endpoints associated with a Service.

They improve scalability compared with relying on a single large Endpoints object.

List EndpointSlices:

```bash
kubectl get endpointslices
```

Inspect a particular Service's EndpointSlices:

```bash
kubectl get endpointslices \
  -l kubernetes.io/service-name=web-service
```

Inspect detailed information:

```bash
kubectl describe endpointslice \
  -l kubernetes.io/service-name=web-service
```

Inspect EndpointSlice addresses:

```bash
kubectl get endpointslices \
  -l kubernetes.io/service-name=web-service \
  -o yaml
```

Important fields include:

* `addressType`
* `endpoints`
* `ports`
* `conditions.ready`
* `conditions.serving`
* `conditions.terminating`
* `targetRef`

EndpointSlices help determine whether Kubernetes has discovered the expected backend Pods and their network addresses.

# 🗁 Debugging Incorrect Service Ports

A Service can have matching endpoints but still fail to deliver traffic when its port configuration is incorrect.

Example:

```yaml
apiVersion: v1
kind: Service

metadata:
  name: web-service

spec:
  selector:
    app: web

  ports:
    - name: http
      port: 80
      targetPort: 8080
```

The port fields have different meanings:

| Field | Meaning |
|---|---|
| `port` | Port exposed by the Service |
| `targetPort` | Port used on backend Pods |
| `nodePort` | Port exposed on cluster nodes for NodePort Services |

Inspect the Service ports:

```bash
kubectl get service web-service \
  -o yaml
```

Inspect the Pod's declared container ports:

```bash
kubectl get pods -l app=web \
  -o yaml
```

The container's actual listening port must match the intended target port.

The `containerPort` field is descriptive configuration; it does not automatically make an application listen on that port.

# 🗁 Debugging ClusterIP Services

A ClusterIP Service is accessible through its internal virtual IP address from within the cluster, subject to networking policies and cluster routing.

Inspect its IP:

```bash
kubectl get service web-service
```

Test access from a temporary Pod:

```bash
kubectl run network-debug \
  --image=curlimages/curl \
  --restart=Never \
  --rm -it \
  -- curl http://web-service
```

Test a specific namespace:

```bash
kubectl run network-debug \
  --image=curlimages/curl \
  --restart=Never \
  --rm -it \
  -- curl http://web-service.production.svc.cluster.local
```

If the request fails, investigate:

* Service selector.
* EndpointSlice addresses.
* Service ports.
* Pod readiness.
* NetworkPolicy restrictions.
* Application listening address.
* CNI networking.

# 🗁 Debugging NodePort Services

A NodePort Service exposes an application through a port on each node.

Inspect the Service:

```bash
kubectl get service web-service
```

Example output:

```text
NAME          TYPE       CLUSTER-IP      EXTERNAL-IP   PORT(S)
web-service   NodePort   10.96.100.20    <none>        80:30080/TCP
```

The application can generally be accessed using:

```text
http://NODE_IP:30080
```

Inspect node addresses:

```bash
kubectl get nodes -o wide
```

Check the NodePort configuration:

```bash
kubectl describe service web-service
```

Common failure causes:

* Incorrect NodePort.
* Node firewall restrictions.
* Node unreachable from the client.
* Missing backend endpoints.
* Incorrect targetPort.
* CNI or Service routing problems.

The NodePort must be allowed through relevant network firewalls and security groups.

# 🗁 Debugging LoadBalancer Services

A LoadBalancer Service requests external load-balancer integration from the cluster environment.

Inspect the Service:

```bash
kubectl get service web-service
```

Inspect detailed information:

```bash
kubectl describe service web-service
```

Example:

```text
NAME          TYPE           CLUSTER-IP      EXTERNAL-IP
web-service   LoadBalancer   10.96.100.20    <pending>
```

An external IP remaining in `Pending` may indicate:

* No cloud load-balancer integration.
* Cloud controller problems.
* Insufficient permissions.
* Incorrect load-balancer configuration.
* Provider quota limitations.
* Missing MetalLB or equivalent bare-metal implementation.

Inspect events:

```bash
kubectl get events \
  --sort-by=.metadata.creationTimestamp
```

Check the cloud provider or load-balancer controller logs when the problem is outside the Kubernetes Service configuration itself.

# 🗁 Debugging Service DNS

Kubernetes provides DNS records for Services.

A typical Service DNS name follows this structure:

```text
SERVICE_NAME.NAMESPACE.svc.cluster.local
```

Example:

```text
web-service.production.svc.cluster.local
```

A client inside the same namespace can usually use:

```text
http://web-service
```

A client in another namespace can use:

```text
http://web-service.production
```

Test DNS resolution:

```bash
nslookup web-service
```

Test the fully qualified domain name:

```bash
nslookup web-service.production.svc.cluster.local
```

Inspect the DNS configuration of a Pod:

```bash
kubectl exec -it web-app -- cat /etc/resolv.conf
```

Common DNS problems include:

* Incorrect Service name.
* Incorrect namespace.
* CoreDNS unavailable.
* NetworkPolicy blocking DNS.
* Incorrect Pod DNS configuration.
* Cluster DNS configuration problems.

# 🗁 Debugging CoreDNS

CoreDNS provides DNS resolution for Kubernetes Services and other configured DNS records.

Inspect CoreDNS Pods:

```bash
kubectl get pods -n kube-system \
  -l k8s-app=kube-dns
```

Inspect the CoreDNS Service:

```bash
kubectl get service kube-dns \
  --namespace kube-system
```

Inspect CoreDNS logs:

```bash
kubectl logs -n kube-system \
  -l k8s-app=kube-dns
```

Inspect CoreDNS configuration:

```bash
kubectl get configmap coredns \
  --namespace kube-system \
  -o yaml
```

Check whether the DNS Pods are ready:

```bash
kubectl get pods -n kube-system
```

If DNS requests fail, investigate CoreDNS availability, its configuration, upstream resolvers, and network connectivity.

# 🗁 Debugging Service Connectivity

A Service can exist and have endpoints while still being unreachable.

Use a temporary debugging Pod:

```bash
kubectl run network-debug \
  --image=nicolaka/netshoot \
  --restart=Never \
  --rm -it \
  -- bash
```

Test DNS:

```bash
nslookup web-service
```

Test HTTP:

```bash
curl -v http://web-service
```

Test a specific port:

```bash
nc -vz web-service 80
```

Test a backend Pod directly:

```bash
curl -v http://10.244.1.10:8080
```

Testing the Pod IP separately helps determine whether the failure is related to Service routing or application connectivity.

# 🗁 Debugging Applications Listening on the Wrong Interface

A common networking problem occurs when an application listens only on the loopback interface.

For example:

```text
127.0.0.1:8080
```

This makes the application accessible only from within its own network namespace.

For a typical Kubernetes application, it should listen on an appropriate Pod network interface, commonly:

```text
0.0.0.0:8080
```

Inspect listening sockets inside a container:

```bash
kubectl exec web-app -- ss -lntp
```

If `ss` is unavailable, use an image containing suitable diagnostic utilities.

Verify that the application:

* Listens on the expected port.
* Binds to an accessible interface.
* Is not restricted to localhost.
* Uses the correct protocol.

# 🗁 Debugging NetworkPolicies Affecting Services

NetworkPolicies control traffic to and from selected Pods when the cluster networking implementation supports their enforcement.

A policy can unintentionally block Service connectivity.

List policies:

```bash
kubectl get networkpolicies --all-namespaces
```

Inspect a policy:

```bash
kubectl describe networkpolicy web-policy \
  --namespace production
```

Inspect the policy manifest:

```bash
kubectl get networkpolicy web-policy \
  --namespace production \
  -o yaml
```

Review:

* `podSelector`
* `policyTypes`
* `ingress`
* `egress`
* `from`
* `to`
* `ports`

For example, if an application Pod is isolated by an ingress policy, the required client traffic must be explicitly allowed.

Also ensure that DNS traffic is permitted when applications depend on DNS resolution.

# 🗁 Debugging Headless Services

A headless Service uses:

```yaml
clusterIP: None
```

Instead of providing a virtual ClusterIP, DNS returns records for the Service's eligible backend endpoints.

Inspect the Service:

```bash
kubectl get service database \
  -o yaml
```

Inspect its EndpointSlices:

```bash
kubectl get endpointslices \
  -l kubernetes.io/service-name=database
```

Test DNS resolution:

```bash
nslookup database
```

A headless Service is commonly used with StatefulSets and applications requiring direct discovery of individual Pods.

Common problems include:

* Incorrect selectors.
* No eligible endpoints.
* Incorrect namespace.
* DNS record expectations that do not match the Service configuration.
* StatefulSet readiness requirements.

# 🗁 Debugging ExternalName Services

An ExternalName Service maps a Kubernetes Service name to an external DNS name.

Example:

```yaml
apiVersion: v1
kind: Service

metadata:
  name: external-api

spec:
  type: ExternalName
  externalName: api.example.com
```

Inspect the Service:

```bash
kubectl describe service external-api
```

Test DNS resolution:

```bash
nslookup external-api
```

Inspect the external target:

```bash
nslookup api.example.com
```

An ExternalName Service provides DNS aliasing. It does not create a proxy, ClusterIP, or load balancer.

If DNS works but the application cannot connect, investigate external DNS, routing, firewall rules, TLS, and the external service itself.

# 🗁 Debugging Services Across Namespaces

Service names are namespace-scoped.

A Service named `database` in the `production` namespace is different from a Service named `database` in the `development` namespace.

Use the fully qualified Service name:

```text
database.production.svc.cluster.local
```

Test it:

```bash
kubectl run network-debug \
  --image=busybox:1.36 \
  --restart=Never \
  --rm -it \
  -- nslookup database.production.svc.cluster.local
```

Verify that:

* The target Service exists.
* The target namespace is correct.
* The Service has eligible endpoints.
* NetworkPolicies permit communication.
* The destination port is correct.

# 🗁 Understanding kube-proxy

In clusters using kube-proxy, kube-proxy watches Service and EndpointSlice changes and programs networking rules to implement Service forwarding.

It can use different operating modes, including:

* `iptables`
* `ipvs`
* `nftables`

Inspect kube-proxy Pods:

```bash
kubectl get pods -n kube-system \
  -l k8s-app=kube-proxy
```

Inspect logs:

```bash
kubectl logs -n kube-system \
  -l k8s-app=kube-proxy
```

Inspect the DaemonSet:

```bash
kubectl describe daemonset kube-proxy \
  --namespace kube-system
```

If Service configuration and endpoints look correct but traffic routing fails, investigate kube-proxy health or the alternative Service dataplane implementation used by the cluster.

Do not assume kube-proxy is present in every Kubernetes cluster.

# 🗁 Debugging Service Traffic with Port Forwarding

Port forwarding provides a temporary path to access a Service or Pod from the local machine.

Forward a Service port:

```bash
kubectl port-forward service/web-service 8080:80
```

Access it locally:

```bash
curl http://localhost:8080
```

Forward a Pod port:

```bash
kubectl port-forward pod/web-app 8080:8080
```

Port forwarding is useful for determining whether the application responds when accessed through the Kubernetes API server's port-forwarding mechanism.

It does not prove that normal Service networking, DNS, ingress, or external load-balancer routing is working correctly.

# 🗁 Debugging Service Configuration with YAML

Inspect the complete Service configuration:

```bash
kubectl get service web-service \
  -o yaml
```

Example:

```yaml
apiVersion: v1
kind: Service

metadata:
  name: web-service
  namespace: production

spec:
  type: ClusterIP

  selector:
    app: web

  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: 8080
```

Verify that:

* The namespace is correct.
* The selector matches the intended Pods.
* The Service port is correct.
* The targetPort matches the application listener.
* The protocol matches the application.
* Matching endpoints exist.

# 🗁 Service Debugging Workflow

Follow this sequence when a Service is unreachable:

```mermaid
flowchart TD
    A["Service Connectivity Failure"] --> B["Inspect Service"]
    B --> C["Check Service Selector"]
    C --> D["Check Matching Pods"]
    D --> E["Inspect EndpointSlices"]
    E --> F["Verify Service and Target Ports"]
    F --> G["Test Pod IP Directly"]
    G --> H["Test Service DNS"]
    H --> I["Test Service Connectivity"]
    I --> J["Inspect NetworkPolicies and Dataplane"]
    J --> K["Identify Root Cause"]
    K --> L["Apply Fix"]
    L --> M["Verify Connectivity"]
```

This sequence separates discovery problems, application problems, DNS problems, and network-routing problems.

# 🗁 Practical Lab: Debug a Service with No Endpoints

Create a Deployment:

```bash
kubectl create deployment web-app \
  --image=nginx:1.28
```

Expose it internally:

```bash
kubectl expose deployment web-app \
  --name=web-service \
  --port=80 \
  --target-port=80
```

Inspect the Service:

```bash
kubectl get service web-service
```

Inspect endpoints:

```bash
kubectl get endpoints web-service
```

Inspect EndpointSlices:

```bash
kubectl get endpointslices \
  -l kubernetes.io/service-name=web-service
```

Now change the Service selector to an incorrect label:

```bash
kubectl patch service web-service \
  -p '{"spec":{"selector":{"app":"missing"}}}'
```

Check endpoints again:

```bash
kubectl get endpoints web-service
```

The Service should no longer discover the Deployment's Pods.

Inspect the actual Pod labels:

```bash
kubectl get pods --show-labels
```

Restore the correct selector:

```bash
kubectl patch service web-service \
  -p '{"spec":{"selector":{"app":"web-app"}}}'
```

Verify:

```bash
kubectl get endpoints web-service
```

The Service should now have matching backend addresses.

Clean up:

```bash
kubectl delete service web-service
kubectl delete deployment web-app
```

# 🗁 Practical Lab: Debug a Port Mismatch

Create a Deployment:

```bash
kubectl create deployment web-app \
  --image=nginx:1.28
```

Create a Service with an incorrect target port:

```bash
kubectl expose deployment web-app \
  --name=broken-service \
  --port=80 \
  --target-port=8080
```

Inspect the Service:

```bash
kubectl describe service broken-service
```

Check the endpoints:

```bash
kubectl get endpoints broken-service
```

The Service may have endpoints even though traffic fails because NGINX normally listens on port 80 rather than 8080.

Test the Service:

```bash
kubectl run network-debug \
  --image=curlimages/curl \
  --restart=Never \
  --rm -it \
  -- curl -v http://broken-service
```

Correct the target port:

```bash
kubectl patch service broken-service \
  -p '{"spec":{"ports":[{"port":80,"targetPort":80}]}}'
```

Test again:

```bash
kubectl run network-debug \
  --image=curlimages/curl \
  --restart=Never \
  --rm -it \
  -- curl -v http://broken-service
```

Clean up:

```bash
kubectl delete service broken-service
kubectl delete deployment web-app
```

# 🗁 Practical Lab: Debug Service DNS

Create a Deployment:

```bash
kubectl create deployment web-app \
  --image=nginx:1.28
```

Expose it as a Service:

```bash
kubectl expose deployment web-app \
  --name=web-service \
  --port=80
```

Create a temporary debugging Pod:

```bash
kubectl run dns-debug \
  --image=busybox:1.36 \
  --restart=Never \
  --rm -it \
  -- sh
```

Inside the debugging Pod, execute:

```bash
nslookup web-service
```

Test the fully qualified name:

```bash
nslookup web-service.default.svc.cluster.local
```

Test HTTP connectivity:

```bash
wget -qO- http://web-service
```

If DNS resolution fails, investigate CoreDNS and Pod DNS configuration.

If DNS succeeds but HTTP fails, investigate Service endpoints, target ports, application health, and network policies.

Clean up:

```bash
kubectl delete service web-service
kubectl delete deployment web-app
```

# 🗁 Common Kubernetes Service Problems

| Problem | Likely Cause | Diagnostic Command |
|---|---|---|
| No endpoints | Incorrect selector or no eligible Pods | `kubectl get endpoints SERVICE` |
| DNS resolution failure | CoreDNS or incorrect Service name | `nslookup SERVICE` |
| Connection refused | Application not listening on target port | `kubectl logs POD` |
| Connection timeout | NetworkPolicy or routing problem | `kubectl describe networkpolicy` |
| Wrong backend Pods | Incorrect selector | `kubectl get pods --show-labels` |
| External IP pending | Load-balancer integration problem | `kubectl describe service SERVICE` |
| NodePort unreachable | Firewall or node networking problem | `kubectl get nodes -o wide` |
| Cross-namespace failure | Incorrect namespace or DNS name | `nslookup SERVICE.NAMESPACE` |
| Intermittent connectivity | Unhealthy backends or network instability | `kubectl get endpointslices` |
| Headless Service DNS issue | Missing eligible endpoints or incorrect DNS expectations | `kubectl describe service SERVICE` |

# 🗁 Service Debugging Best Practices

* Inspect Service configuration before modifying it.
* Verify selectors against actual Pod labels.
* Inspect EndpointSlices rather than relying exclusively on legacy Endpoints.
* Confirm that backend Pods are ready.
* Verify Service ports and target ports.
* Test Pod IP connectivity separately from Service connectivity.
* Test DNS resolution from inside the cluster.
* Inspect CoreDNS when name resolution fails.
* Review NetworkPolicies when traffic is blocked.
* Investigate kube-proxy or the cluster's alternative dataplane when Service routing fails.
* Use port forwarding for targeted application diagnostics, not as proof of normal networking health.
* Check external firewall and load-balancer configuration for externally exposed Services.
* Preserve diagnostic evidence before changing production networking resources.
* Verify that traffic reaches the intended backend after applying a fix.

# 🗁 Key Takeaways

* Kubernetes Services provide stable network endpoints for applications.
* Service selectors determine which Pods become backends.
* EndpointSlices represent the network endpoints associated with Services.
* A Service without eligible endpoints cannot route traffic to application Pods.
* Incorrect `port` and `targetPort` values can cause connectivity failures.
* ClusterIP, NodePort, and LoadBalancer Services have different exposure mechanisms.
* Kubernetes DNS enables Service discovery through namespace-aware DNS names.
* CoreDNS provides cluster DNS functionality.
* NetworkPolicies can restrict Service traffic.
* kube-proxy or an alternative networking dataplane implements Service routing.
* Testing Pod IPs, Service DNS, and Service connectivity separately helps isolate failures.
* Effective Service debugging requires tracing traffic from the client to the backend Pod.
