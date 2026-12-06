# Kubernetes Services

Kubernetes Services provide a stable network endpoint for accessing a group of Pods.

Pods are temporary resources. They can be created, deleted, replaced, or rescheduled to different nodes. Their IP addresses may change during their lifecycle.

A Service solves this problem by providing a consistent network identity that forwards traffic to matching Pods.

Services are fundamental to Kubernetes networking and enable communication between applications, internal components, and external clients.

Common use cases include:

* Exposing an application inside a cluster.
* Connecting frontend and backend applications.
* Providing access to databases.
* Exposing applications outside a cluster.
* Distributing traffic across multiple Pods.
* Enabling service discovery through DNS.
* Providing stable endpoints for changing workloads.

# 🗁 What Is a Kubernetes Service?

A Service is a Kubernetes API resource that defines a logical group of Pods and a policy for accessing them.

A Service typically identifies Pods through label selectors.

Kubernetes continuously manages the Service's backend endpoints based on the matching Pods.

Example architecture:

```mermaid
flowchart TD
    A["Client Application"] --> B["Kubernetes Service"]
    B --> C["Pod 1"]
    B --> D["Pod 2"]
    B --> E["Pod 3"]
```

The client communicates with the Service rather than depending on individual Pod IP addresses.

# 🗁 Why Services Are Needed

Consider an application running three frontend Pods.

Each Pod has its own IP address:

| Pod | IP Address |
|---|---|
| frontend-1 | 10.244.1.10 |
| frontend-2 | 10.244.2.15 |
| frontend-3 | 10.244.3.20 |

If a Pod is deleted and recreated, its IP address may change.

Applications that directly depend on individual Pod IP addresses become difficult to maintain.

A Service provides a stable virtual IP address and DNS name.

```mermaid
flowchart TD
    A["Frontend Client"] --> B["Backend Service"]
    B --> C["Backend Pod 1"]
    B --> D["Backend Pod 2"]
    B --> E["Backend Pod 3"]
```

The Service continues to provide a stable endpoint even when its backend Pods change.

# 🗁 Service Architecture

A Kubernetes Service works with several networking components:

* Service API object.
* Label selectors.
* EndpointSlices.
* Cluster networking.
* kube-proxy or another service data-plane implementation.
* CoreDNS for DNS-based service discovery.

A simplified architecture:

```mermaid
flowchart TD
    A["Application Client"] --> B["Service DNS Name"]
    B --> C["Service ClusterIP"]
    C --> D["Service Data Plane"]
    D --> E["EndpointSlice"]
    E --> F["Pod 1"]
    E --> G["Pod 2"]
    E --> H["Pod 3"]
```

EndpointSlices maintain information about the network endpoints associated with a Service.

The Service data plane uses these endpoints to direct traffic.

# 🗁 Creating a Basic Service

A Service uses the `v1` API.

First, create an application Deployment.

Save the following configuration as `deployment.yaml`.

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: nginx-deployment

spec:
  replicas: 3

  selector:
    matchLabels:
      app: nginx

  template:
    metadata:
      labels:
        app: nginx

    spec:
      containers:
        - name: nginx
          image: nginx:stable

          ports:
            - containerPort: 80
```

Apply the Deployment:

```bash
kubectl apply -f deployment.yaml
```

Create a Service:

```yaml
apiVersion: v1
kind: Service

metadata:
  name: nginx-service

spec:
  selector:
    app: nginx

  ports:
    - protocol: TCP
      port: 80
      targetPort: 80

  type: ClusterIP
```

Save it as `service.yaml`.

Apply the Service:

```bash
kubectl apply -f service.yaml
```

Inspect Services:

```bash
kubectl get services
```

Short form:

```bash
kubectl get svc
```

Inspect the Service:

```bash
kubectl describe service nginx-service
```

The Service selects Pods carrying the label `app: nginx`.

# 🗁 Service Selectors

Selectors determine which Pods belong to a Service.

Example:

```yaml
spec:
  selector:
    app: nginx
```

This selector matches Pods with the following label:

```yaml
metadata:
  labels:
    app: nginx
```

A Service can select multiple Pods when they share the required labels.

Inspect Pod labels:

```bash
kubectl get pods --show-labels
```

Inspect Service endpoints:

```bash
kubectl get endpoints nginx-service
```

For modern Kubernetes networking, EndpointSlices are the preferred scalable representation:

```bash
kubectl get endpointslices \
  -l kubernetes.io/service-name=nginx-service
```

If a Service has no matching ready endpoints, check the Pod labels and readiness status.

# 🗁 Service Ports

A Service can define multiple port-related fields.

| Field | Purpose |
|---|---|
| `port` | Port exposed by the Service |
| `targetPort` | Port on the selected Pod |
| `protocol` | Network protocol, such as TCP or UDP |
| `name` | Optional identifier for a Service port |
| `nodePort` | Port exposed on cluster nodes for NodePort Services |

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
      protocol: TCP
      port: 80
      targetPort: 8080
```

In this example:

* Clients connect to Service port `80`.
* Kubernetes forwards traffic to Pod port `8080`.
* The Service uses TCP.

# 🗁 Named Target Ports

A Service can reference a named container port instead of specifying a numeric target port.

Example Pod container:

```yaml
containers:
  - name: web
    image: nginx:stable

    ports:
      - name: http
        containerPort: 80
```

Corresponding Service:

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
      targetPort: http
```

Named ports make configurations easier to maintain when applications expose multiple ports.

The referenced port name must exist on the selected Pods.

# 🗁 Service Types

Kubernetes supports four primary Service types:

| Type | Purpose |
|---|---|
| ClusterIP | Exposes a Service inside the cluster |
| NodePort | Exposes a Service through a port on each node |
| LoadBalancer | Requests an external load balancer from a supported provider |
| ExternalName | Maps a Service name to an external DNS name |

`ClusterIP` is the default Service type.

Choose the Service type according to the application's network accessibility requirements.

# 🗁 ClusterIP Overview

ClusterIP exposes a Service through an internal virtual IP address.

It is primarily used for communication between applications inside the cluster.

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
    - port: 8080
      targetPort: 8080
```

Retrieve its IP address:

```bash
kubectl get service backend-service
```

Access it from another Pod:

```bash
curl http://backend-service:8080
```

ClusterIP Services are not directly accessible from outside the cluster through their virtual IP under normal cluster networking.

Detailed coverage is provided in `02-cluster-ip.md`.

# 🗁 NodePort Overview

NodePort exposes a Service through a port on every node's network interface.

External clients can access the application using:

```text
http://NODE_IP:NODE_PORT
```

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
      targetPort: 80
      nodePort: 30080
```

The default NodePort allocation range is `30000-32767`, although it can be configured on the API server.

Detailed coverage is provided in `03-node-port.md`.

# 🗁 LoadBalancer Overview

LoadBalancer exposes a Service through an external load balancer.

It is commonly used in managed cloud Kubernetes environments.

Example:

```yaml
apiVersion: v1
kind: Service

metadata:
  name: public-web

spec:
  type: LoadBalancer

  selector:
    app: web

  ports:
    - port: 80
      targetPort: 80
```

Inspect its external address:

```bash
kubectl get service public-web
```

The external address is assigned by the infrastructure provider or an installed load balancer implementation.

Detailed coverage is provided in `04-load-balancer.md`.

# 🗁 ExternalName Overview

ExternalName maps a Kubernetes Service name to an external DNS name.

It does not create a proxy or select Pods.

Example:

```yaml
apiVersion: v1
kind: Service

metadata:
  name: external-database

spec:
  type: ExternalName
  externalName: database.example.com
```

Applications can reference:

```text
external-database
```

The DNS system returns a CNAME mapping to:

```text
database.example.com
```

ExternalName is useful when applications should access external services through a stable internal service name.

# 🗁 Service Discovery

Kubernetes supports service discovery through DNS.

When a Service is created, cluster DNS makes its name available to workloads using the cluster DNS configuration.

For example:

```text
backend-service
```

Within the same namespace, applications can normally use the short Service name.

A fully qualified Service DNS name follows this pattern:

```text
SERVICE.NAMESPACE.svc.CLUSTER_DOMAIN
```

Example:

```text
backend-service.production.svc.cluster.local
```

The default cluster domain is commonly `cluster.local`, but it can be configured differently.

Service discovery allows applications to communicate without hardcoding Pod IP addresses.

Detailed coverage is provided in `05-service-discovery.md`.

# 🗁 Headless Services

A headless Service does not allocate a ClusterIP.

Set `clusterIP: None` to create one.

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
    - port: 5432
      targetPort: 5432
```

Inspect the Service:

```bash
kubectl get service database-headless
```

A headless Service provides DNS records for its selected endpoints rather than a single virtual Service IP.

It is commonly used with StatefulSets when applications need to discover individual Pods.

# 🗁 Services Without Selectors

A Service does not always need a Pod selector.

A selectorless Service can represent endpoints managed outside the normal Pod selection mechanism.

Example:

```yaml
apiVersion: v1
kind: Service

metadata:
  name: external-service

spec:
  ports:
    - name: http
      port: 80
      targetPort: 8080
```

An EndpointSlice can then be created separately to describe the external endpoint.

Example:

```yaml
apiVersion: discovery.k8s.io/v1
kind: EndpointSlice

metadata:
  name: external-service-1

  labels:
    kubernetes.io/service-name: external-service
    endpointslice.kubernetes.io/managed-by: manual

addressType: IPv4

ports:
  - name: http
    protocol: TCP
    port: 8080

endpoints:
  - addresses:
      - "192.0.2.50"

    conditions:
      ready: true
```

Apply both resources:

```bash
kubectl apply -f external-service.yaml
kubectl apply -f external-endpointslice.yaml
```

The address `192.0.2.50` is an example documentation address and must be replaced with the actual reachable endpoint.

This approach is useful when integrating external databases, legacy systems, or services outside the Kubernetes cluster.

# 🗁 Service Session Affinity

By default, Service traffic can be distributed among available backend endpoints.

Kubernetes supports session affinity using `sessionAffinity`.

Example:

```yaml
apiVersion: v1
kind: Service

metadata:
  name: sticky-service

spec:
  selector:
    app: web

  sessionAffinity: ClientIP

  ports:
    - port: 80
      targetPort: 80
```

Supported values:

* `None`
* `ClientIP`

`ClientIP` attempts to direct traffic from the same client IP address to the same backend Pod.

The default is `None`.

Session affinity is not a substitute for application-level session management.

# 🗁 Service Traffic Policies

Kubernetes provides traffic policies that influence where Service traffic is routed.

Important fields include:

* `internalTrafficPolicy`
* `externalTrafficPolicy`

Example:

```yaml
apiVersion: v1
kind: Service

metadata:
  name: node-local-service

spec:
  type: ClusterIP

  internalTrafficPolicy: Local

  selector:
    app: web

  ports:
    - port: 80
      targetPort: 80
```

`internalTrafficPolicy: Local` restricts internal Service traffic to endpoints on the same node as the client.

For NodePort and LoadBalancer Services, `externalTrafficPolicy` can be used to control how external traffic is routed.

Common values are:

* `Cluster`
* `Local`

The `Local` policy can preserve the original client source IP in supported traffic paths, but traffic sent to a node without a local endpoint may not be forwarded to another node.

# 🗁 Service Health and Readiness

Service endpoint availability depends on Pod readiness.

A Pod that is not ready is normally excluded from regular Service traffic.

Example readiness probe:

```yaml
containers:
  - name: nginx
    image: nginx:stable

    ports:
      - containerPort: 80

    readinessProbe:
      httpGet:
        path: /
        port: 80

      initialDelaySeconds: 5
      periodSeconds: 10
```

Inspect Pod readiness:

```bash
kubectl get pods
```

Inspect Service endpoints:

```bash
kubectl get endpointslices \
  -l kubernetes.io/service-name=nginx-service
```

Readiness probes help prevent traffic from reaching application instances that are not ready to serve requests.

# 🗁 Service Labels and Annotations

Services support labels and annotations.

Labels help organize and select Kubernetes resources.

Annotations store additional metadata for tools and controllers.

Example:

```yaml
apiVersion: v1
kind: Service

metadata:
  name: web-service

  labels:
    app: web
    environment: production

  annotations:
    description: "Frontend application service"

spec:
  selector:
    app: web

  ports:
    - port: 80
      targetPort: 80
```

Inspect labels and annotations:

```bash
kubectl get service web-service --show-labels
```

Display the full configuration:

```bash
kubectl get service web-service -o yaml
```

# 🗁 Service Management Commands

Common commands:

| Command | Purpose |
|---|---|
| `kubectl get services` | List Services |
| `kubectl get svc` | Short form for listing Services |
| `kubectl describe svc NAME` | Inspect Service details |
| `kubectl get endpoints NAME` | Inspect legacy Endpoints |
| `kubectl get endpointslices` | List EndpointSlices |
| `kubectl expose deployment NAME --port=80` | Expose a Deployment |
| `kubectl apply -f FILE.yaml` | Create or update a Service |
| `kubectl edit svc NAME` | Edit a Service |
| `kubectl delete svc NAME` | Delete a Service |
| `kubectl get svc -o wide` | Display additional Service information |

Expose a Deployment:

```bash
kubectl expose deployment nginx-deployment \
  --name=nginx-service \
  --port=80 \
  --target-port=80 \
  --type=ClusterIP
```

Inspect all Services:

```bash
kubectl get svc -A
```

# 🗁 Testing Service Connectivity

A temporary Pod can be used to test Service connectivity.

Create a temporary BusyBox Pod:

```bash
kubectl run network-test \
  --image=busybox:1.36 \
  --restart=Never \
  --command -- sleep 3600
```

Test a Service:

```bash
kubectl exec network-test -- \
  wget -qO- http://nginx-service
```

Alternatively, use a temporary curl Pod:

```bash
kubectl run curl-test \
  --image=curlimages/curl \
  --restart=Never \
  -it --rm \
  -- curl http://nginx-service
```

For DNS testing:

```bash
kubectl exec network-test -- \
  nslookup nginx-service
```

These tests help verify Service routing and DNS resolution from within the cluster.

# 🗁 Kubernetes Service Troubleshooting

Common Service problems include:

| Problem | Possible Cause |
|---|---|
| Service has no endpoints | Selector does not match Pod labels |
| Connection refused | Application is not listening on the target port |
| Connection timeout | Network policy or network connectivity issue |
| DNS lookup fails | DNS configuration or CoreDNS problem |
| Wrong application receives traffic | Incorrect selector or overlapping labels |
| External IP remains pending | No external load balancer implementation |
| Service is unreachable externally | Incorrect exposure type or network configuration |
| Some requests fail | Unhealthy Pods or application failures |

**List Services**

```bash
kubectl get services -A
```

**Inspect Service details**

```bash
kubectl describe service nginx-service
```

**Check matching Pods**

```bash
kubectl get pods -l app=nginx -o wide
```

**Inspect EndpointSlices**

```bash
kubectl get endpointslices \
  -l kubernetes.io/service-name=nginx-service
```

**Inspect DNS Pods**

```bash
kubectl get pods -n kube-system
```

**Inspect application logs**

```bash
kubectl logs <pod-name>
```

A systematic troubleshooting process should verify the Service selector, matching Pod labels, Pod readiness, target port, endpoint addresses, and network policies.

# 🗁 Kubernetes Service Best Practices

* Use Services instead of hardcoding Pod IP addresses.
* Choose the appropriate Service type.
* Use meaningful Service names.
* Define explicit port names when multiple ports are present.
* Ensure selectors match the intended Pod labels.
* Configure readiness probes.
* Monitor Service endpoints and EndpointSlices.
* Use ClusterIP for internal application communication.
* Use LoadBalancer or Ingress-based exposure when appropriate.
* Restrict external exposure to required applications.
* Use headless Services for workloads that require direct endpoint discovery.
* Avoid relying on session affinity as the only session management mechanism.
* Configure traffic policies according to network requirements.
* Apply NetworkPolicies to control permitted traffic.
* Test service discovery and connectivity from inside the cluster.

# 🗁 Practical Service Exercise

Create an NGINX Deployment and expose it through a ClusterIP Service.

**Step 1: Create a namespace**

```bash
kubectl create namespace services-lab
```

**Step 2: Create a Deployment**

Save as `nginx-deployment.yaml`.

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: nginx-deployment
  namespace: services-lab

spec:
  replicas: 3

  selector:
    matchLabels:
      app: nginx

  template:
    metadata:
      labels:
        app: nginx

    spec:
      containers:
        - name: nginx
          image: nginx:stable

          ports:
            - containerPort: 80
```

**Step 3: Apply the Deployment**

```bash
kubectl apply -f nginx-deployment.yaml
```

**Step 4: Create a Service**

Save as `nginx-service.yaml`.

```yaml
apiVersion: v1
kind: Service

metadata:
  name: nginx-service
  namespace: services-lab

spec:
  type: ClusterIP

  selector:
    app: nginx

  ports:
    - name: http
      port: 80
      targetPort: 80
      protocol: TCP
```

**Step 5: Apply the Service**

```bash
kubectl apply -f nginx-service.yaml
```

**Step 6: Inspect the resources**

```bash
kubectl get deployments,services,pods \
  -n services-lab
```

**Step 7: Inspect Service endpoints**

```bash
kubectl get endpointslices \
  -n services-lab \
  -l kubernetes.io/service-name=nginx-service
```

**Step 8: Test connectivity**

```bash
kubectl run curl-test \
  --namespace=services-lab \
  --image=curlimages/curl \
  --restart=Never \
  -it --rm \
  -- curl http://nginx-service
```

The command should return the default NGINX welcome page HTML.

**Step 9: Test DNS resolution**

```bash
kubectl run dns-test \
  --namespace=services-lab \
  --image=busybox:1.36 \
  --restart=Never \
  -it --rm \
  -- nslookup nginx-service
```

**Step 10: Scale the Deployment**

```bash
kubectl scale deployment nginx-deployment \
  --replicas=5 \
  -n services-lab
```

Inspect the endpoints again:

```bash
kubectl get endpointslices \
  -n services-lab \
  -l kubernetes.io/service-name=nginx-service
```

The Service automatically reflects the matching available endpoints.

**Step 11: Clean up**

```bash
kubectl delete namespace services-lab
```

# 🗁 Summary

Kubernetes Services provide stable network access to changing Pod workloads.

Important concepts include:

* Service architecture.
* Label selectors.
* Service ports and target ports.
* ClusterIP, NodePort, LoadBalancer, and ExternalName.
* Headless Services.
* Selectorless Services and EndpointSlices.
* DNS-based service discovery.
* Session affinity and traffic policies.
* Readiness and endpoint management.
* Service connectivity and troubleshooting.

Services provide the networking foundation for communication between Kubernetes applications and their dependencies.
