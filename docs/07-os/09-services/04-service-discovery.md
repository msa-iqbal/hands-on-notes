# Service Discovery

Service discovery is the process of identifying available services and determining how clients can communicate with them.

In operating systems and distributed applications, services may run on different processes, machines, containers, or network environments. Clients need a reliable way to locate these services without depending on manually configured addresses.

Service discovery provides mechanisms for registering services, finding their network endpoints, and maintaining information about their availability.

# 🗁 Service Discovery Fundamentals

### 🖆 What Is Service Discovery?

Service discovery is a mechanism that allows applications and system components to locate services dynamically.

A service discovery system typically maintains information such as:

* Service name.
* Network address.
* Port number.
* Protocol.
* Service instance identifier.
* Health status.
* Metadata and configuration.
* Availability information.

For example, an application may need to communicate with a database service. Instead of hardcoding the database server's IP address, the application can query a discovery mechanism to obtain its current endpoint.

### 🖆 Why Service Discovery Is Important

Service discovery helps systems handle changing infrastructure.

Without discovery mechanisms, applications may depend on manually maintained addresses and configuration files.

Common benefits include:

* Dynamic endpoint resolution.
* Reduced hardcoded configuration.
* Easier service scaling.
* Improved infrastructure flexibility.
* Support for failover.
* Integration with load balancing.
* Better management of distributed applications.

### 🖆 Service Discovery Versus DNS

DNS resolves domain names into network records, commonly IP addresses.

Service discovery can provide additional information about service instances, health, metadata, and availability.

| Feature | DNS | Service Discovery |
|---|---|---|
| Primary purpose | Resolve domain names | Locate service instances |
| Address resolution | Yes | Yes |
| Health awareness | Not inherently | Often supported |
| Instance metadata | Limited | Commonly supported |
| Dynamic registration | Supported through DNS updates | Commonly supported |
| Load balancing | Some DNS-based approaches | Often integrated or coordinated |
| Typical use | Hostname resolution | Application-to-service communication |

DNS can also be used as a service discovery mechanism, especially in environments where DNS records are dynamically updated.

# 🗁 Service Discovery Architecture

### 🖆 Main Components

A service discovery architecture commonly includes:

* **Service provider:** The application or process offering functionality.
* **Service registry:** Stores service registration information.
* **Service consumer:** The application that needs to locate another service.
* **Discovery mechanism:** Allows consumers to query available services.
* **Health checker:** Determines whether registered instances are operational.
* **Load balancer:** Selects an appropriate service instance when multiple instances exist.

### 🖆 Basic Service Discovery Flow

```mermaid
flowchart TD
    A["Service Provider"] --> B["Register Endpoint"]
    B --> C["Service Registry"]
    D["Service Consumer"] --> E["Discovery Request"]
    E --> C
    C --> F["Available Service Endpoints"]
    F --> D
    D --> G["Connect to Service"]
```

### 🖆 Service Registration

Service registration is the process of publishing a service's availability and endpoint information.

A registration may contain:

```json
{
  "name": "payment-service",
  "instance_id": "payment-01",
  "address": "10.0.0.15",
  "port": 8080,
  "protocol": "http",
  "health_check": "/health"
}
```

The registry uses this information to help consumers locate the service.

### 🖆 Service Lookup

Service lookup allows a consumer to request information about a service.

For example, a consumer requesting `payment-service` may receive one or more available endpoints.

The discovery system can return:

* One endpoint.
* Multiple service instances.
* A load-balanced endpoint.
* A service-specific DNS name.
* An error if no healthy instances are available.

# 🗁 Service Discovery Models

### 🖆 Client-Side Discovery

In client-side discovery, the client queries the service registry and selects an appropriate service instance.

The client is responsible for choosing an endpoint and establishing the connection.

```mermaid
flowchart TD
    A["Client Application"] --> B["Service Registry"]
    B --> C["Available Instances"]
    C --> A
    A --> D["Service Instance A"]
    A --> E["Service Instance B"]
    A --> F["Service Instance C"]
```

Advantages:

* Direct control over instance selection.
* Flexible load-balancing strategies.
* No separate discovery proxy is required.

Disadvantages:

* Discovery logic must be implemented in clients.
* Different clients may use different selection strategies.
* Client applications become more complex.

### 🖆 Server-Side Discovery

In server-side discovery, the client sends requests to a load balancer or routing component.

That component queries or uses service registry information to select a service instance.

```mermaid
flowchart TD
    A["Client Application"] --> B["Load Balancer or Router"]
    B --> C["Service Discovery Information"]
    C --> B
    B --> D["Service Instance A"]
    B --> E["Service Instance B"]
    B --> F["Service Instance C"]
```

Advantages:

* Discovery logic is centralized.
* Clients do not need to implement instance selection.
* Load-balancing policies can be managed centrally.

Disadvantages:

* Requires additional infrastructure.
* The routing component becomes operationally important.
* Misconfiguration can affect multiple clients.

### 🖆 DNS-Based Discovery

DNS-based discovery uses DNS records to publish service endpoints.

A client resolves a service name to obtain an address.

Example:

```bash
dig api.example.internal
```

DNS-based discovery is widely used because many applications already support hostname resolution.

However, DNS caching and TTL behavior can affect how quickly clients observe endpoint changes.

# 🗁 Service Registry

### 🖆 What Is a Service Registry?

A service registry is a centralized or distributed data store containing information about available service instances.

It allows service providers to register themselves and consumers to discover them.

A registry may store:

* Service names.
* Instance identifiers.
* IP addresses.
* Ports.
* Protocol information.
* Health status.
* Tags and metadata.
* Registration timestamps.

### 🖆 Registration Lifecycle

A typical registration lifecycle includes:

1. Service instance starts.
2. Instance registers its endpoint.
3. Registry stores its information.
4. Health checks monitor the instance.
5. Consumers discover the instance.
6. Instance periodically renews its registration when required.
7. Instance stops or becomes unhealthy.
8. Registry removes or marks the instance unavailable.

### 🖆 Registration Methods

Common registration methods include:

* Self-registration by the service.
* Registration by a deployment platform.
* Registration through an orchestration system.
* DNS record updates.
* Registration by an external agent.

### 🖆 Registry Consistency

In distributed environments, multiple registry nodes may maintain service information.

Important considerations include:

* Data replication.
* Network partitions.
* Registration expiration.
* Consistency guarantees.
* Failure detection.
* Recovery after node failures.

A registry must balance availability, consistency, and the freshness of service information according to system requirements.

# 🗁 Health Checks

### 🖆 What Is a Health Check?

A health check determines whether a service instance is functioning sufficiently to receive requests.

A service may be registered but unable to handle requests because of an internal failure.

Health checks help discovery systems identify such instances.

### 🖆 Health Check Types

| Type | Description |
|---|---|
| Process check | Verifies that the process is running |
| TCP check | Verifies that a network connection can be established |
| HTTP check | Requests an HTTP health endpoint |
| Command check | Executes a command to evaluate health |
| Dependency check | Verifies required external dependencies |
| Functional check | Tests a representative service operation |

### 🖆 Health Check Example

A web service may expose an endpoint:

```http
GET /health HTTP/1.1
Host: localhost:8080
```

A successful response might be:

```json
{
  "status": "healthy"
}
```

Test the endpoint:

```bash
curl -i http://localhost:8080/health
```

### 🖆 Liveness and Readiness

Liveness and readiness represent different health conditions.

* **Liveness:** Indicates whether the service process is functioning.
* **Readiness:** Indicates whether the service can accept requests.

A service can be alive but not ready.

For example, an application may still be initializing its database connection while its main process is running.

### 🖆 Health Check Failures

A health check can fail because of:

* Process termination.
* Network interruption.
* Application deadlock.
* Database unavailability.
* Excessive resource utilization.
* Failed initialization.
* Incorrect health-check configuration.

Health-check thresholds and timeouts should be designed carefully to avoid removing healthy instances because of temporary delays.

# 🗁 Service Discovery and Load Balancing

### 🖆 Multiple Service Instances

A service may run several instances to support increased traffic and availability.

For example:

```mermaid
flowchart TD
    A["Application Clients"] --> B["Service Discovery"]
    B --> C["Service Instance Registry"]
    C --> D["Instance 1"]
    C --> E["Instance 2"]
    C --> F["Instance 3"]
```

The discovery system provides endpoint information, while a load-balancing mechanism distributes requests among available instances.

### 🖆 Load-Balancing Strategies

Common strategies include:

* **Round robin:** Distributes requests sequentially across instances.
* **Least connections:** Selects an instance with fewer active connections.
* **Random selection:** Chooses an instance randomly.
* **Weighted distribution:** Assigns traffic according to configured instance weights.
* **Latency-based selection:** Prefers instances with lower observed response times.

### 🖆 Instance Removal

When an instance becomes unhealthy or stops running, the discovery system should prevent new requests from being directed to it.

The system may use:

* Health-check failures.
* Registration expiration.
* Explicit deregistration.
* Orchestration events.
* Administrative removal.

Existing connections may require separate handling.

# 🗁 Service Discovery Technologies

### 🖆 DNS

DNS is a fundamental name-resolution system that can support service discovery.

Useful commands:

```bash
dig example.com
nslookup example.com
getent hosts example.com
```

### 🖆 Consul

Consul is a service networking platform that provides service registration, discovery, health checking, and configuration capabilities.

Typical features include:

* Service catalog.
* Health checks.
* DNS-based discovery.
* HTTP API.
* Key-value storage.
* Service mesh integration.

### 🖆 etcd

etcd is a distributed key-value store commonly used to maintain configuration and coordination data.

It provides consistency guarantees useful for distributed systems.

Kubernetes uses etcd to store cluster state, including information about resources managed by the control plane.

### 🖆 Kubernetes Service Discovery

Kubernetes provides built-in service discovery for workloads running inside a cluster.

A Kubernetes Service provides a stable network identity for a group of matching Pods.

For example:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: backend-service
spec:
  selector:
    app: backend
  ports:
    - name: http
      port: 80
      targetPort: 8080
  type: ClusterIP
```

Applications inside the same namespace can commonly access this service through:

```text
http://backend-service
```

Kubernetes DNS resolves the service name to its cluster network identity.

### 🖆 Service Mesh

A service mesh provides infrastructure for managing service-to-service communication.

Common capabilities include:

* Service discovery integration.
* Traffic routing.
* Load balancing.
* Mutual TLS.
* Observability.
* Retry policies.
* Traffic management.

Examples include Istio and Linkerd.

# 🗁 Service Discovery Security

### 🖆 Authentication

Service registration and discovery interfaces should require appropriate authentication.

Only authorized services or infrastructure components should be allowed to register or modify endpoints.

### 🖆 Authorization

Authorization policies determine which components can:

* Register services.
* Modify service metadata.
* Query service information.
* Remove service instances.
* Change health-check configuration.

### 🖆 Encrypted Communication

Service discovery communication may contain internal infrastructure information.

Use encryption to protect sensitive information in transit.

### 🖆 Network Segmentation

Discovery systems should be accessible only from authorized network segments whenever possible.

This reduces exposure of internal service topology and management interfaces.

### 🖆 Stale Registration Protection

Stale registrations can direct clients to unavailable endpoints.

Use health checks, registration expiration, and deregistration mechanisms to keep service information current.

# 🗁 Troubleshooting Service Discovery

### 🖆 Service Cannot Be Found

Possible causes:

* Incorrect service name.
* Missing registration.
* DNS resolution failure.
* Registry connectivity problems.
* Namespace or network-scope mismatch.
* Expired registration.

Useful commands:

```bash
getent hosts backend-service
dig backend-service
```

### 🖆 Service Endpoint Is Unreachable

Check:

* Whether the service process is running.
* Whether the expected port is listening.
* Whether firewall rules permit communication.
* Whether the advertised address is correct.
* Whether the service is bound to the expected interface.

Useful commands:

```bash
ss -lntup
```

```bash
nc -vz 10.0.0.15 8080
```

### 🖆 Stale Service Information

Possible causes:

* DNS caching.
* Incorrect TTL values.
* Failed deregistration.
* Registry replication delays.
* Unresponsive health checks.

Inspect the discovery records and compare them with the actual service instances.

### 🖆 Health Check Failures

Investigate:

* Health endpoint behavior.
* Timeout configuration.
* Dependency availability.
* Application logs.
* Network connectivity.
* Health-check frequency and thresholds.

# 🗁 Practical Exercises

### 🖆 Exercise: Explore DNS Resolution

Resolve a public domain:

```bash
dig example.com
```

Inspect its records:

```bash
dig example.com A
dig example.com AAAA
dig example.com MX
```

Document the difference between hostname resolution and service discovery.

### 🖆 Exercise: Inspect a Local Service Endpoint

List listening TCP sockets:

```bash
sudo ss -lntp
```

Choose a local service and record:

* Process name.
* Listening address.
* Port number.
* Transport protocol.

### 🖆 Exercise: Build a Simple Service Registry

Create a small JSON file containing multiple service instances.

Example:

```json
{
  "service": "backend",
  "instances": [
    {
      "id": "backend-01",
      "address": "10.0.0.11",
      "port": 8080,
      "status": "healthy"
    },
    {
      "id": "backend-02",
      "address": "10.0.0.12",
      "port": 8080,
      "status": "healthy"
    }
  ]
}
```

Write a small program that:

* Reads the registry.
* Finds instances by service name.
* Filters unhealthy instances.
* Returns an available endpoint.

### 🖆 Exercise: Explore Kubernetes Discovery

If a Kubernetes cluster is available, list services:

```bash
kubectl get services --all-namespaces
```

Inspect service endpoints:

```bash
kubectl get endpoints --all-namespaces
```

On clusters using EndpointSlices:

```bash
kubectl get endpointslices --all-namespaces
```

Compare the service's stable identity with the individual workload endpoints.

# 🗁 Key Takeaways

* Service discovery allows applications to locate available service instances dynamically.
* A service registry stores endpoint and metadata information.
* Client-side discovery lets clients select instances directly.
* Server-side discovery delegates instance selection to a routing component.
* DNS can provide name-based service discovery.
* Health checks help identify unavailable service instances.
* Readiness and liveness describe different aspects of service health.
* Load balancing distributes requests across available instances.
* Consul, etcd, Kubernetes, and service meshes support different aspects of service discovery.
* Authentication, authorization, encryption, and accurate registration improve discovery security and reliability.
