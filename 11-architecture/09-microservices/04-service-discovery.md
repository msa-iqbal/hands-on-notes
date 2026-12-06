# Service Discovery

Service discovery is the mechanism that allows microservices to locate and communicate with other services dynamically.

In a distributed system, service instances may be created, terminated, restarted, or moved between machines. Their network addresses can change frequently because of container orchestration, auto-scaling, deployment, and infrastructure failures.

Hardcoding IP addresses and ports creates fragile dependencies.

Service discovery solves this problem by providing a mechanism to identify available service instances and route communication to them.

# 🗁 What Is Service Discovery?

Service discovery is the process of finding the network location of a service instance at runtime.

A service instance is a running application process that provides a particular capability.

For example, an application may have several instances of Inventory Service:

```text
Inventory Service
├── Instance 1: 10.0.1.10:8080
├── Instance 2: 10.0.1.11:8080
└── Instance 3: 10.0.1.12:8080
```

Order Service needs a reliable way to locate an available Inventory Service instance without maintaining a hardcoded list of addresses.

```mermaid id="y8c1tf"
flowchart TD
    O[Order Service] --> D[Service Discovery]
    D --> I1[Inventory Instance 1]
    D --> I2[Inventory Instance 2]
    D --> I3[Inventory Instance 3]
```

Service discovery provides dynamic location information and helps distribute communication across available instances.

# 🗁 Why Service Discovery Is Important

Microservices environments are dynamic.

Instances can change because of:

* Application deployments.
* Container restarts.
* Horizontal scaling.
* Infrastructure failures.
* Auto-scaling policies.
* Network changes.
* Service migrations.

Without service discovery, developers may need to manually update network addresses whenever infrastructure changes.

Service discovery provides:

**Dynamic service location**

Services can locate other services without hardcoded instance addresses.

**Load distribution**

Requests can be directed to different available instances.

**Failure awareness**

Unhealthy instances can be excluded from routing.

**Scalability**

New service instances can become discoverable automatically.

**Deployment flexibility**

Services can move between machines without requiring every consumer to update its configuration.

**Infrastructure abstraction**

Applications can depend on logical service names instead of physical network locations.

# 🗁 Service Discovery Architecture

A typical service discovery system contains several components.

| Component | Responsibility |
|---|---|
| Service provider | Registers its availability |
| Service consumer | Requests a service location |
| Service registry | Stores service instance information |
| Health checker | Determines instance health |
| Load balancer | Selects an instance for requests |
| Discovery mechanism | Resolves logical service names |

```mermaid id="r0wq8v"
flowchart TD
    P[Service Provider] --> R[Service Registry]
    H[Health Checker] --> R

    C[Service Consumer] --> D[Discovery Mechanism]
    D --> R
    D --> L[Load Balancer]
    L --> P
```

The exact architecture depends on whether discovery is implemented on the client side or server side.

# 🗁 Service Registration

Service registration is the process through which a service instance makes its availability known to the discovery system.

A registration record may contain:

* Service name.
* Instance identifier.
* IP address.
* Port.
* Protocol.
* Health status.
* Metadata.
* Version.
* Environment.
* Registration timestamp.

Example registration:

```json id="q9g5yb"
{
  "serviceName": "inventory-service",
  "instanceId": "inventory-01",
  "address": "10.0.1.10",
  "port": 8080,
  "protocol": "http",
  "version": "1.2.0",
  "environment": "production",
  "status": "healthy"
}
```

A registry can store multiple instances under the same logical service name.

# 🗁 Service Deregistration

Service deregistration removes an instance from the registry when it is no longer available.

Common reasons include:

* Graceful application shutdown.
* Container termination.
* Deployment replacement.
* Administrative removal.
* Instance failure detection.

A graceful shutdown should ideally follow this sequence:

```mermaid id="jbdq5x"
flowchart TD
    A[Shutdown Requested] --> B[Stop Accepting New Traffic]
    B --> C[Complete or Drain Active Requests]
    C --> D[Deregister Instance]
    D --> E[Terminate Application]
```

Deregistration prevents new requests from being routed to an instance that is intentionally shutting down.

Unexpected failures may prevent graceful deregistration, which is why health checks and expiration mechanisms are also necessary.

# 🗁 Service Registry

A service registry is a central or distributed directory containing information about available service instances.

Example registry:

| Service | Instance | Address | Status |
|---|---|---|---|
| inventory-service | inventory-01 | 10.0.1.10:8080 | Healthy |
| inventory-service | inventory-02 | 10.0.1.11:8080 | Healthy |
| inventory-service | inventory-03 | 10.0.1.12:8080 | Unhealthy |
| payment-service | payment-01 | 10.0.2.10:8080 | Healthy |

The discovery mechanism uses this information to locate suitable instances.

Common service registry technologies include:

* Consul.
* etcd.
* Apache ZooKeeper.
* Eureka.

Some infrastructure platforms provide service discovery without requiring application teams to operate a separate registry.

# 🗁 Client-Side Service Discovery

In client-side discovery, the service consumer is responsible for locating an available service instance.

The consumer queries the service registry, selects an instance, and sends the request directly to it.

```mermaid id="x4n9pl"
sequenceDiagram
    participant O as Order Service
    participant R as Service Registry
    participant I as Inventory Service

    O->>R: Find Inventory Instances
    R-->>O: Return Available Instances
    O->>O: Select Instance
    O->>I: Send Request
    I-->>O: Return Response
```

**Advantages**

* Direct communication between services.
* No additional server-side discovery proxy required.
* Client can implement custom load-balancing strategies.
* Flexible instance-selection policies.

**Disadvantages**

* Discovery logic must exist in clients.
* Client libraries may become more complex.
* Different services may implement inconsistent selection policies.
* Registry integration must be maintained across consumers.

**Common examples**

* Netflix Eureka with a client-side load-balancing component.
* Applications using Consul APIs for service lookup.
* Custom discovery clients.

# 🗁 Server-Side Service Discovery

In server-side discovery, the client sends requests to a stable endpoint, such as a load balancer or routing proxy.

That component discovers or already knows the available service instances and forwards the request.

```mermaid id="q5m0xk"
sequenceDiagram
    participant O as Order Service
    participant L as Load Balancer
    participant R as Service Registry
    participant I as Inventory Service

    O->>L: Request inventory-service
    L->>R: Resolve Service Instances
    R-->>L: Available Instances
    L->>I: Forward Request
    I-->>L: Response
    L-->>O: Return Response
```

**Advantages**

* Discovery logic is centralized.
* Clients do not need registry-specific libraries.
* Routing policies can be managed centrally.
* Easier to enforce consistent traffic-management rules.

**Disadvantages**

* Additional network infrastructure.
* The routing layer requires high availability.
* Additional network hops may increase latency.
* Proxy configuration and operation introduce complexity.

**Common examples**

* Kubernetes Services.
* Cloud load balancers.
* Reverse proxies.
* Service mesh data planes.

# 🗁 Client-Side vs Server-Side Discovery

| Characteristic | Client-Side | Server-Side |
|---|---|---|
| Instance selection | Client | Proxy or load balancer |
| Registry access | Usually client | Routing infrastructure |
| Client complexity | Higher | Lower |
| Network hops | Often fewer | Usually additional hop |
| Load-balancing policy | Client controlled | Centralized |
| Infrastructure | Discovery-aware clients | Routing infrastructure |
| Example | Eureka-based discovery | Kubernetes Service |

Both approaches are valid. The choice depends on the platform, infrastructure, operational model, and application requirements.

# 🗁 Health Checks

Health checks determine whether a service instance is capable of receiving traffic.

A service can be registered but still be unhealthy.

For example, an instance may be running while its database connection is unavailable.

Common health-check types include:

**Liveness check**

Determines whether the application process is functioning or should be restarted.

**Readiness check**

Determines whether the application is ready to receive requests.

**Startup check**

Determines whether the application has completed its initialization process.

```mermaid id="xv4jmr"
flowchart TD
    A[Service Instance] --> B[Health Check]
    B --> C{Healthy and Ready?}
    C -->|Yes| D[Keep in Traffic Pool]
    C -->|No| E[Remove from Traffic Pool]
    E --> F[Recovery or Restart]
    F --> B
```

Health checks should test meaningful dependencies without becoming unnecessarily expensive.

# 🗁 Health Check Endpoints

HTTP-based services commonly expose health endpoints.

Example:

```http
GET /health
```

A basic response:

```json
{
  "status": "UP"
}
```

A more detailed response may include component health:

```json
{
  "status": "UP",
  "components": {
    "database": {
      "status": "UP"
    },
    "messageBroker": {
      "status": "UP"
    },
    "cache": {
      "status": "UP"
    }
  }
}
```

Health endpoints should not expose sensitive infrastructure details to unauthorized clients.

# 🗁 Heartbeats and Leases

A heartbeat is a periodic signal sent by a service instance to indicate that it is still active.

A service registry can use heartbeats to determine whether a registered instance remains available.

A lease is a time-limited registration that remains valid only while it is periodically renewed.

Example:

```text
Instance Registration
       |
       v
Heartbeat Sent
       |
       v
Registry Renews Lease
       |
       v
Wait for Next Heartbeat
       |
       +---- Heartbeat Received ----> Continue
       |
       +---- Lease Expires ---------> Remove Instance
```

These mechanisms help detect instances that crash without executing graceful deregistration.

However, temporary network failures can also interrupt heartbeats. Failure detection should therefore account for network instability and avoid unnecessarily removing healthy instances.

# 🗁 DNS-Based Service Discovery

DNS-based discovery uses DNS records to resolve logical service names into network addresses.

For example:

```text
inventory-service.internal
```

may resolve to one or more IP addresses.

A DNS record could look like:

```text
inventory-service.internal  A  10.0.1.10
inventory-service.internal  A  10.0.1.11
```

Applications can use the service name rather than maintaining individual IP addresses.

**Advantages**

* Familiar networking mechanism.
* Broad application compatibility.
* No application-specific registry client required.
* Integrates naturally with container platforms.

**Limitations**

* DNS caching can delay discovery updates.
* TTL configuration affects how quickly changes propagate.
* DNS resolution does not automatically guarantee application health.
* Load distribution depends on the DNS and client behavior.

DNS-based discovery is widely used in container and cloud environments.

# 🗁 Kubernetes Service Discovery

Kubernetes provides built-in service discovery through Service resources and cluster DNS.

A Kubernetes Service exposes a stable logical endpoint for a group of matching Pods.

For example, a Service can select Pods using labels.

Service definition:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: inventory-service
spec:
  selector:
    app: inventory
  ports:
    - name: http
      port: 80
      targetPort: 8080
  type: ClusterIP
```

Matching Pods:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: inventory-pod
  labels:
    app: inventory
spec:
  containers:
    - name: inventory
      image: example/inventory:1.0
      ports:
        - containerPort: 8080
```

Other Pods in the cluster can access the service through:

```text
http://inventory-service
```

A fully qualified cluster DNS name commonly follows this pattern:

```text
inventory-service.namespace.svc.cluster.local
```

Kubernetes uses Service resources and associated networking components to route traffic to eligible backend endpoints.

# 🗁 Kubernetes Service Types

Kubernetes provides several Service types.

| Type | Purpose |
|---|---|
| ClusterIP | Internal cluster communication |
| NodePort | Exposes a service through a port on each node |
| LoadBalancer | Integrates with supported external load balancers |
| ExternalName | Maps a service name to an external DNS name |

For internal microservice communication, ClusterIP is commonly used.

# 🗁 Headless Services

A headless Service does not allocate a regular cluster virtual IP.

It is configured with:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: inventory-headless
spec:
  clusterIP: None
  selector:
    app: inventory
  ports:
    - port: 8080
      targetPort: 8080
```

DNS resolution can return the addresses of individual matching Pods rather than a single virtual Service IP.

Headless Services are useful when clients need to discover individual instances, such as certain clustered databases and stateful applications.

# 🗁 Service Discovery with Consul

Consul is a service networking platform that provides service discovery, health checking, and service configuration capabilities.

It supports service registration and lookup.

Example service definition:

```json
{
  "service": {
    "name": "inventory-service",
    "id": "inventory-01",
    "address": "10.0.1.10",
    "port": 8080,
    "check": {
      "http": "http://10.0.1.10:8080/health",
      "interval": "10s"
    }
  }
}
```

A service can be registered with Consul, and consumers can query the registry to locate healthy instances.

Example DNS lookup:

```bash
dig @127.0.0.1 -p 8600 inventory-service.service.consul
```

Consul can also integrate with service mesh architectures through Consul service networking.

# 🗁 Service Discovery with Eureka

Netflix Eureka is a service registry commonly associated with Spring Cloud microservices.

It provides:

* Service registration.
* Service lookup.
* Instance metadata.
* Health-related status management.
* Registry replication and availability mechanisms.

A Spring Boot application can register with Eureka using configuration such as:

```yaml
spring:
  application:
    name: inventory-service

eureka:
  client:
    service-url:
      defaultZone: http://localhost:8761/eureka/
```

A Eureka server can be configured separately to provide the registry.

Eureka is often used in Java and Spring-based distributed applications.

# 🗁 Service Discovery with etcd

etcd is a distributed key-value store designed to provide reliable configuration and coordination data.

It is commonly used by Kubernetes as part of its control-plane architecture.

Service discovery implementations can use etcd to store:

* Service registrations.
* Instance addresses.
* Configuration.
* Lease information.
* Coordination metadata.

etcd provides consistent distributed data operations and watch mechanisms that allow clients to observe changes.

It is important to distinguish etcd itself from a complete service discovery solution: applications or platforms must implement the registration, health, and routing behavior around it.

# 🗁 Service Discovery with ZooKeeper

Apache ZooKeeper is a distributed coordination service.

It can support service discovery by storing service information in a hierarchical namespace.

A typical design may use:

```text
/services
    /inventory-service
        /instance-01
        /instance-02
    /payment-service
        /instance-01
```

Ephemeral nodes can represent active service instances and disappear when their sessions expire.

ZooKeeper also provides watches so clients can observe changes in registry data.

It is useful in distributed coordination systems, although many modern application platforms provide simpler discovery mechanisms.

# 🗁 Service Discovery and Load Balancing

Service discovery identifies available instances, while load balancing distributes requests among those instances.

These capabilities often work together.

```mermaid id="h62ax9"
flowchart TD
    C[Service Consumer] --> D[Service Discovery]
    D --> L[Load Balancer]

    L --> I1[Instance 1]
    L --> I2[Instance 2]
    L --> I3[Instance 3]
```

Common load-balancing strategies include:

**Round Robin**

Distributes requests sequentially among available instances.

**Weighted Round Robin**

Assigns more requests to instances with higher configured weights.

**Least Connections**

Prefers the instance with fewer active connections.

**Random Selection**

Selects an instance randomly from the available pool.

**Consistent Hashing**

Maps requests or keys to instances using a hashing strategy.

The appropriate strategy depends on workload characteristics and application requirements.

# 🗁 Service Discovery and Service Mesh

A service mesh provides infrastructure for managing service-to-service communication.

It commonly uses proxies deployed alongside services or at the network level.

A service mesh can provide:

* Service discovery integration.
* Traffic routing.
* Load balancing.
* Mutual TLS.
* Retry policies.
* Circuit breaking.
* Telemetry.
* Traffic splitting.

```mermaid id="tr8w0x"
flowchart TD
    A[Order Service] --> AP[Order Proxy]
    AP --> BP[Inventory Proxy]
    BP --> B[Inventory Service]

    AP --> M[Service Mesh Control Plane]
    BP --> M
```

The control plane distributes configuration, while proxies handle much of the data-plane communication.

A service mesh can simplify consistent traffic management, but it also introduces operational complexity and resource overhead.

# 🗁 Service Discovery Failure Scenarios

Service discovery itself can fail or provide outdated information.

Common scenarios include:

| Scenario | Potential impact |
|---|---|
| Registry unavailable | New lookups may fail |
| Stale registration | Requests may target unavailable instances |
| Failed health checks | Healthy instances may be removed incorrectly |
| DNS cache delays | Clients may use outdated addresses |
| Network partition | Registry and services may disagree |
| Incorrect registration | Consumers receive invalid endpoints |
| Registration race condition | Service becomes discoverable before it is ready |

Mitigation strategies include:

* Running registries with appropriate redundancy.
* Applying health checks.
* Using registration leases.
* Supporting graceful shutdown.
* Configuring suitable DNS TTL values.
* Caching valid discovery information where appropriate.
* Monitoring registry health.
* Implementing retry and timeout policies.

# 🗁 Security Considerations

Service discovery infrastructure contains sensitive information about internal network topology and service locations.

Security controls should include:

* Authentication for registry access.
* Authorization for registration and lookup.
* TLS encryption.
* Access control for administrative operations.
* Protection of service metadata.
* Network restrictions.
* Audit logging.
* Secure handling of service credentials.

Unauthorized registration can be particularly dangerous because an attacker may attempt to register a malicious instance under a trusted service name.

# 🗁 Common Service Discovery Anti-Patterns

**Hardcoded service IP addresses**

Applications depend on infrastructure details that can change.

**Registering unhealthy instances**

Consumers receive addresses of services that cannot handle requests.

**Ignoring deregistration**

Terminated instances remain in the registry until stale records are removed.

**Using discovery as a substitute for resilience**

Finding an instance does not guarantee that the next request will succeed.

**Overly frequent health checks**

Aggressive health checking can create unnecessary traffic and false failure detection.

**Single registry without redundancy**

Registry failure becomes a critical infrastructure failure.

**Uncontrolled DNS caching**

Consumers continue using stale service addresses.

**Exposing internal registry information publicly**

Internal topology and metadata become unnecessarily accessible.

# 🗁 Practical Implementation Workflow

A typical service discovery implementation can follow these steps:

1. Choose the discovery mechanism supported by the deployment platform.
2. Define logical service names.
3. Configure service registration.
4. Define health and readiness checks.
5. Configure instance deregistration.
6. Implement or configure service lookup.
7. Integrate load balancing.
8. Define failure and timeout behavior.
9. Secure registration and discovery operations.
10. Monitor registry health and service availability.

For Kubernetes deployments, built-in Service resources and cluster DNS are often sufficient.

For other environments, Consul, Eureka, or an appropriate cloud-native discovery mechanism may be suitable.

# 🗁 Service Discovery Checklist

* [ ] Services use logical names instead of hardcoded instance addresses.
* [ ] Service instances register correctly.
* [ ] Unavailable instances are removed or excluded.
* [ ] Health and readiness checks are configured.
* [ ] Graceful shutdown includes traffic draining and deregistration.
* [ ] Discovery results are refreshed appropriately.
* [ ] Load balancing distributes requests correctly.
* [ ] Registry availability is monitored.
* [ ] Network and registry failures are handled.
* [ ] Registration and lookup are secured.
* [ ] Service metadata does not expose sensitive information.
* [ ] Discovery behavior is tested during scaling and deployment.

# 🗁 Summary

Service discovery enables microservices to locate available instances dynamically.

The key concepts are:

* Service registration and deregistration.
* Service registries.
* Client-side and server-side discovery.
* Health checks and heartbeats.
* DNS-based discovery.
* Kubernetes Services and cluster DNS.
* Consul, Eureka, etcd, and ZooKeeper.
* Load balancing.
* Service mesh integration.
* Registry security and failure handling.

A reliable service discovery mechanism allows microservices to adapt to changing infrastructure without depending on permanently configured network addresses.
