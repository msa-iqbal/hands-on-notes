# Kubernetes ClusterIP Services

ClusterIP is the default Kubernetes Service type. It exposes an application through an internal virtual IP address that is reachable from within the Kubernetes cluster.

ClusterIP Services provide stable network endpoints for communication between applications, APIs, databases, and other internal components.

They are commonly used in microservice architectures where applications need to communicate without exposing every component to external networks.

# 🗁 What Is ClusterIP?

A ClusterIP Service provides an internal IP address for a logical group of Pods.

Kubernetes maintains the Service's backend endpoints and routes traffic to eligible Pods.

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
    - protocol: TCP
      port: 8080
      targetPort: 8080
```

The Service receives a virtual IP address from the cluster's configured Service CIDR.

Inspect the Service:

```bash
kubectl get services
```

Example output:

```text
NAME              TYPE        CLUSTER-IP      PORT(S)
backend-service   ClusterIP   10.96.120.15   8080/TCP
```

The displayed IP is an example. Actual addresses depend on cluster configuration.

# 🗁 ClusterIP Architecture

A ClusterIP Service provides a stable endpoint between clients and backend Pods.

```mermaid
flowchart TD
    A["Frontend Pod"] --> B["Backend Service"]
    B --> C["ClusterIP: 10.96.120.15"]
    C --> D["Service Data Plane"]
    D --> E["Backend Pod 1"]
    D --> F["Backend Pod 2"]
    D --> G["Backend Pod 3"]
```

The client connects to the Service IP or DNS name instead of directly addressing individual Pods.

The Kubernetes service data plane handles traffic forwarding to eligible endpoints.

# 🗁 ClusterIP Characteristics

Important characteristics include:

* Internal cluster accessibility by default.
* Stable virtual IP address.
* DNS-based service discovery.
* Pod selection through labels.
* Traffic distribution across eligible endpoints.
* Support for TCP, UDP, and SCTP where supported by the cluster networking implementation.
* No external load balancer is automatically provisioned.
* No NodePort is required.

ClusterIP is suitable for internal application communication.

# 🗁 Creating a ClusterIP Service

First, create a Deployment.

Save the following configuration as `backend-deployment.yaml`.

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: backend-deployment

spec:
  replicas: 3

  selector:
    matchLabels:
      app: backend

  template:
    metadata:
      labels:
        app: backend

    spec:
      containers:
        - name: nginx
          image: nginx:stable

          ports:
            - containerPort: 80
```

Create the Deployment:

```bash
kubectl apply -f backend-deployment.yaml
```

Create a ClusterIP Service.

Save as `backend-service.yaml`.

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
      protocol: TCP
      port: 8080
      targetPort: 80
```

Apply the Service:

```bash
kubectl apply -f backend-service.yaml
```

Inspect both resources:

```bash
kubectl get deployments,services
```

The Service accepts connections on port `8080` and forwards them to port `80` on selected Pods.

# 🗁 Understanding ClusterIP Ports

A ClusterIP Service uses several networking fields.

| Field | Description | Example |
|---|---|---|
| `port` | Port exposed by the Service | `8080` |
| `targetPort` | Destination port on the Pod | `80` |
| `protocol` | Network protocol | `TCP` |
| `name` | Optional Service port identifier | `http` |
| `clusterIP` | Internal virtual IP address | `10.96.120.15` |

Example traffic flow:

```text
Client Pod
    |
    | http://backend-service:8080
    |
Backend Service
    |
    | Target Port: 80
    |
Backend Pod
```

The client does not need to know the individual Pod IP addresses.

# 🗁 Accessing ClusterIP by IP Address

Retrieve the Service IP:

```bash
kubectl get service backend-service
```

Retrieve only the ClusterIP:

```bash
kubectl get service backend-service \
  -o jsonpath='{.spec.clusterIP}'
```

Example:

```text
10.96.120.15
```

A client Pod inside the cluster can access the Service using its IP:

```bash
curl http://10.96.120.15:8080
```

The command must execute from a network location with access to the cluster's Service network.

# 🗁 Accessing ClusterIP by DNS

Kubernetes provides DNS records for Services through the cluster DNS system.

Within the same namespace, a client can use the Service name:

```bash
curl http://backend-service:8080
```

From another namespace, use the namespace-qualified name:

```bash
curl http://backend-service.production:8080
```

The fully qualified name follows this format:

```text
SERVICE.NAMESPACE.svc.CLUSTER_DOMAIN
```

Example:

```text
backend-service.production.svc.cluster.local
```

The cluster domain is configurable and is not necessarily `cluster.local`.

DNS-based access is generally preferable to hardcoding Service IP addresses.

# 🗁 Testing ClusterIP Connectivity

Create a temporary Pod to test connectivity.

```bash
kubectl run curl-test \
  --image=curlimages/curl \
  --restart=Never \
  --command -- sleep 3600
```

Execute a request:

```bash
kubectl exec curl-test -- \
  curl http://backend-service:8080
```

Test the Service using its IP:

```bash
kubectl exec curl-test -- \
  curl http://10.96.120.15:8080
```

Test DNS resolution:

```bash
kubectl exec curl-test -- \
  nslookup backend-service
```

Inspect the temporary Pod:

```bash
kubectl get pod curl-test
```

Delete it after testing:

```bash
kubectl delete pod curl-test
```

# 🗁 ClusterIP Endpoint Management

A ClusterIP Service uses EndpointSlices to represent its backend endpoints.

When a Service selects Pods, Kubernetes controllers maintain EndpointSlices containing information about those endpoints.

Inspect EndpointSlices:

```bash
kubectl get endpointslices \
  -l kubernetes.io/service-name=backend-service
```

Inspect detailed endpoint information:

```bash
kubectl describe endpointslice \
  -l kubernetes.io/service-name=backend-service
```

The older Endpoints resource can also be inspected:

```bash
kubectl get endpoints backend-service
```

EndpointSlices are the preferred modern API for scalable endpoint representation.

If the Service has no endpoints, investigate:

* Incorrect Service selectors.
* Missing Pod labels.
* Pods that are not ready.
* Pods that have not been created successfully.
* Incorrect namespace assumptions.

# 🗁 ClusterIP Load Distribution

A ClusterIP Service can distribute incoming connections across eligible backend endpoints.

Example:

```mermaid
flowchart TD
    A["Client"] --> B["ClusterIP Service"]
    B --> C["Service Data Plane"]
    C --> D["Backend Pod 1"]
    C --> E["Backend Pod 2"]
    C --> F["Backend Pod 3"]
```

Kubernetes does not promise an exact equal distribution of application requests across Pods.

The actual behavior depends on the service data plane, connection patterns, session affinity, and endpoint availability.

For example, long-lived TCP connections generally remain associated with the selected backend rather than being redistributed for every application request.

# 🗁 Session Affinity with ClusterIP

ClusterIP Services can use session affinity to influence backend selection.

Example:

```yaml
apiVersion: v1
kind: Service

metadata:
  name: sticky-backend

spec:
  type: ClusterIP

  selector:
    app: backend

  sessionAffinity: ClientIP

  ports:
    - port: 8080
      targetPort: 80
```

Supported values:

* `None`
* `ClientIP`

The default is `None`.

With `ClientIP`, connections from the same client IP are directed to the same backend endpoint while the affinity remains valid.

Configure the timeout when necessary:

```yaml
spec:
  sessionAffinity: ClientIP

  sessionAffinityConfig:
    clientIP:
      timeoutSeconds: 3600
```

The default ClientIP affinity timeout is three hours.

Session affinity does not replace application-level session storage or distributed session management.

# 🗁 ClusterIP and Readiness Probes

Readiness probes determine whether a container is ready to receive Service traffic.

Example Deployment:

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: web-deployment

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

When a Pod is not ready, it is normally excluded from regular Service traffic.

Inspect readiness:

```bash
kubectl get pods
```

Inspect Service endpoints:

```bash
kubectl get endpointslices \
  -l kubernetes.io/service-name=web-service
```

Readiness probes help prevent traffic from reaching application instances that are not prepared to handle requests.

# 🗁 Headless Service vs ClusterIP

A standard ClusterIP Service receives a virtual IP address.

A headless Service explicitly sets `clusterIP: None`.

| Feature | ClusterIP | Headless Service |
|---|---|---|
| Virtual IP | Allocated | Not allocated |
| DNS response | Normally returns Service IP | Returns endpoint records |
| Service-level virtual IP routing | Yes | No |
| Typical use case | Internal application access | Direct endpoint discovery |
| StatefulSet integration | Possible | Common |

Example headless Service:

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

Headless Services are especially useful when applications need to discover individual backend Pods.

# 🗁 Exposing ClusterIP for Local Development

A ClusterIP Service is normally not directly reachable from outside the cluster.

However, `kubectl port-forward` can create a temporary local connection for development and debugging.

Example:

```bash
kubectl port-forward service/backend-service 8080:8080
```

The local machine can then access:

```text
http://localhost:8080
```

The port-forward process must remain running while the connection is used.

This method is useful for testing internal services without exposing them publicly.

# 🗁 ClusterIP Security Considerations

ClusterIP does not automatically provide application-level access control.

Internal reachability should be managed through appropriate network and application security controls.

Recommended practices:

* Use NetworkPolicies to restrict permitted Pod communication.
* Apply least-privilege access to service accounts.
* Protect sensitive endpoints with authentication.
* Use TLS for connections that require encryption.
* Avoid exposing administrative services unnecessarily.
* Monitor internal service traffic.
* Separate workloads using namespaces where appropriate.
* Avoid assuming that internal network traffic is inherently trusted.

A Service defines network access and endpoint selection, not authorization rules for application operations.

# 🗁 ClusterIP Troubleshooting

Common problems include:

| Problem | Possible Cause |
|---|---|
| Service has no ClusterIP | Headless Service or invalid configuration |
| Service has no endpoints | Selector does not match eligible Pods |
| Connection refused | Application is not listening on the target port |
| Connection timeout | NetworkPolicy or connectivity issue |
| DNS lookup fails | CoreDNS or DNS configuration problem |
| HTTP 404 | Application route does not exist |
| Service responds inconsistently | Backend application or endpoint problem |

**Inspect the Service**

```bash
kubectl describe service backend-service
```

**Check matching Pods**

```bash
kubectl get pods -l app=backend -o wide
```

**Check Pod readiness**

```bash
kubectl get pods
```

**Inspect EndpointSlices**

```bash
kubectl get endpointslices \
  -l kubernetes.io/service-name=backend-service
```

**Inspect Service IP**

```bash
kubectl get service backend-service -o wide
```

**Test DNS**

```bash
kubectl run dns-test \
  --image=busybox:1.36 \
  --restart=Never \
  -it --rm \
  -- nslookup backend-service
```

**Inspect NetworkPolicies**

```bash
kubectl get networkpolicies -A
```

A systematic troubleshooting process should verify the Service configuration, Pod labels, readiness state, target ports, endpoint addresses, DNS resolution, and network policies.

# 🗁 ClusterIP Best Practices

* Use ClusterIP for internal application communication.
* Prefer DNS names over hardcoded Service IP addresses.
* Use meaningful Service names.
* Ensure selectors match the intended Pods.
* Configure readiness probes.
* Define explicit target ports.
* Monitor EndpointSlices.
* Use NetworkPolicies to restrict internal traffic.
* Avoid exposing sensitive internal services unnecessarily.
* Use headless Services when direct endpoint discovery is required.
* Configure session affinity only when the application requires it.
* Use port forwarding for temporary development access.
* Keep application authentication independent of network exposure.

# 🗁 Practical ClusterIP Exercise

Create a backend application and expose it using a ClusterIP Service.

**Step 1: Create a namespace**

```bash
kubectl create namespace clusterip-lab
```

**Step 2: Create a Deployment**

Save as `backend-deployment.yaml`.

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: backend
  namespace: clusterip-lab

spec:
  replicas: 3

  selector:
    matchLabels:
      app: backend

  template:
    metadata:
      labels:
        app: backend

    spec:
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

Apply it:

```bash
kubectl apply -f backend-deployment.yaml
```

**Step 3: Create the ClusterIP Service**

Save as `backend-service.yaml`.

```yaml
apiVersion: v1
kind: Service

metadata:
  name: backend-service
  namespace: clusterip-lab

spec:
  type: ClusterIP

  selector:
    app: backend

  ports:
    - name: http
      protocol: TCP
      port: 8080
      targetPort: 80
```

Apply it:

```bash
kubectl apply -f backend-service.yaml
```

**Step 4: Inspect the Service**

```bash
kubectl get services -n clusterip-lab
```

**Step 5: Inspect backend Pods**

```bash
kubectl get pods -n clusterip-lab -o wide
```

**Step 6: Inspect EndpointSlices**

```bash
kubectl get endpointslices \
  -n clusterip-lab \
  -l kubernetes.io/service-name=backend-service
```

**Step 7: Test Service connectivity**

```bash
kubectl run curl-test \
  --namespace=clusterip-lab \
  --image=curlimages/curl \
  --restart=Never \
  -it --rm \
  -- curl http://backend-service:8080
```

**Step 8: Test DNS resolution**

```bash
kubectl run dns-test \
  --namespace=clusterip-lab \
  --image=busybox:1.36 \
  --restart=Never \
  -it --rm \
  -- nslookup backend-service
```

**Step 9: Scale the Deployment**

```bash
kubectl scale deployment backend \
  --replicas=5 \
  -n clusterip-lab
```

Check the updated Pods:

```bash
kubectl get pods -n clusterip-lab
```

**Step 10: Test the Service again**

```bash
kubectl run curl-test \
  --namespace=clusterip-lab \
  --image=curlimages/curl \
  --restart=Never \
  -it --rm \
  -- curl http://backend-service:8080
```

**Step 11: Clean up**

```bash
kubectl delete namespace clusterip-lab
```

# 🗁 Summary

ClusterIP is the default Kubernetes Service type and provides an internal virtual IP address for accessing backend Pods.

Important concepts include:

* ClusterIP architecture.
* Service ports and target ports.
* Service DNS resolution.
* EndpointSlice management.
* Traffic distribution.
* Session affinity.
* Readiness probes.
* Headless Services.
* Local development access.
* Network security and troubleshooting.

ClusterIP is the foundation of internal Service communication in Kubernetes.
