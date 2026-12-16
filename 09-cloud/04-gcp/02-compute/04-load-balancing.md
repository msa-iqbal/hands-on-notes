# Google Cloud Load Balancing

**Google Cloud Load Balancing** is a managed networking service that distributes incoming traffic across multiple backend resources.

It helps applications handle large volumes of requests while improving availability, scalability, performance, and fault tolerance.

Google Cloud provides different load balancing solutions for HTTP(S), TCP, SSL, and other network traffic patterns.

Load balancing is commonly used with Compute Engine virtual machines, Managed Instance Groups, Google Kubernetes Engine, and serverless backends such as Cloud Run.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Understand load balancing and its purpose.
* Explain Google Cloud Load Balancing architecture.
* Differentiate Application Load Balancers and Network Load Balancers.
* Understand external and internal load balancing.
* Configure backend services and health checks.
* Understand URL maps, forwarding rules, and target proxies.
* Integrate load balancers with Managed Instance Groups.
* Understand global and regional load balancing.
* Apply load balancing security and performance best practices.

# 🗁 What Is Load Balancing?

Load balancing distributes incoming network traffic across multiple backend resources.

Instead of sending every request to one server, a load balancer distributes requests among multiple healthy servers.

For example, an application may use three backend servers:

```text
                 Internet Users
                       │
                       ▼
                Load Balancer
                       │
          ┌────────────┼────────────┐
          │            │            │
          ▼            ▼            ▼
       Server 1     Server 2     Server 3
          │            │            │
          └────────────┼────────────┘
                       │
                       ▼
                 Application
```

If one server becomes unhealthy, the load balancer can stop directing traffic to that backend according to its health-check and backend-selection configuration.

# 🗁 Why Load Balancing Is Important

Load balancing provides several benefits.

**High availability**

Traffic can be distributed across multiple backend instances, reducing dependence on a single server.

**Horizontal scalability**

Applications can serve more traffic by adding backend instances.

**Fault tolerance**

Unhealthy backends can be excluded from normal traffic distribution.

**Performance**

Traffic distribution helps prevent individual servers from becoming overloaded.

**Global application delivery**

Global load balancing can route users to suitable backends across multiple regions.

**Centralized traffic management**

A single entry point can distribute requests to multiple services.

# 🗁 Google Cloud Load Balancing Architecture

Google Cloud Load Balancing uses multiple configuration components to receive, route, and distribute traffic.

```mermaid
flowchart TD
    A["Clients"]
    A --> B["Forwarding Rule"]
    B --> C["Load Balancer Frontend"]
    C --> D["Target Proxy or Backend Handler"]
    D --> E["URL Map or Routing Configuration"]
    E --> F["Backend Service"]
    F --> G["Health Checks"]
    F --> H["Backend Resources"]
    H --> I["VM Instance 1"]
    H --> J["VM Instance 2"]
    H --> K["VM Instance 3"]
```

The exact components depend on the load balancer type.

# 🗁 Major Load Balancer Components

**Forwarding rule**

A forwarding rule defines the frontend IP address, protocol, and port configuration that receives traffic.

**Frontend**

The frontend is the client-facing entry point of the load balancer.

**Target proxy**

A target proxy handles supported proxy-based load balancing traffic and connects the frontend to the routing configuration.

**URL map**

A URL map defines how HTTP(S) requests are routed according to hostnames, paths, and other supported matching rules.

**Backend service**

A backend service defines the backend resources, health checks, balancing configuration, and related policies.

**Backend resources**

Backends can include supported VM instance groups, network endpoint groups, and other supported backend types.

**Health checks**

Health checks determine whether backend resources are healthy enough to receive traffic.

# 🗁 Types of Google Cloud Load Balancers

Google Cloud provides several load balancing products.

The main categories include:

| Load Balancer | OSI Layer | Typical Traffic |
|---|---|---|
| Application Load Balancer | Layer 7 | HTTP and HTTPS |
| Proxy Network Load Balancer | Layer 4 | TCP or SSL traffic |
| Passthrough Network Load Balancer | Layer 4 | TCP, UDP, and supported IP traffic |

These categories have different deployment scopes and traffic-handling capabilities.

# 🗁 Application Load Balancer

An Application Load Balancer operates at Layer 7 of the OSI model.

It understands application-level protocols such as HTTP and HTTPS.

It can route traffic based on:

* Hostnames.
* URL paths.
* HTTP request attributes.
* Configured routing rules.
* Backend service configuration.

Example:

```text
https://example.com/api
        │
        ▼
Application Load Balancer
        │
        ├── /api/*       → API Backend
        ├── /admin/*     → Admin Backend
        └── /*           → Web Backend
```

Application Load Balancers are useful for websites, REST APIs, microservices, and web applications.

# 🗁 External Application Load Balancer

An External Application Load Balancer receives traffic from clients outside the VPC network.

It can distribute traffic to supported backends according to its global or regional deployment model.

Common use cases include:

* Public websites.
* Internet-facing APIs.
* Global web applications.
* Multi-region application delivery.

External Application Load Balancers support HTTP and HTTPS traffic.

# 🗁 Internal Application Load Balancer

An Internal Application Load Balancer distributes traffic inside a VPC network.

It provides private application access without requiring the application to be directly exposed through a public frontend.

Common use cases include:

* Internal microservices.
* Private APIs.
* Enterprise applications.
* Internal web applications.
* Service-to-service communication.

Example:

```text
Internal Application
        │
        ▼
Internal Application Load Balancer
        │
        ├── Private Backend 1
        ├── Private Backend 2
        └── Private Backend 3
```

# 🗁 Network Load Balancer

Network Load Balancers operate at Layer 4.

They distribute network traffic using transport-layer and network-layer information rather than HTTP URL routing.

Google Cloud provides proxy-based and passthrough network load balancing options.

**Proxy Network Load Balancer**

A proxy-based Network Load Balancer terminates the client connection at the load balancer and establishes a separate connection to the backend.

It is useful for supported TCP and SSL proxying workloads.

**Passthrough Network Load Balancer**

A passthrough Network Load Balancer forwards traffic to backends without terminating the client connection at the load balancer.

It preserves the original client source IP address and is suitable for supported TCP, UDP, and other IP-based workloads.

# 🗁 Proxy vs Passthrough Load Balancing

| Feature | Proxy Network Load Balancer | Passthrough Network Load Balancer |
|---|---|---|
| Connection handling | Terminates client connection | Preserves client connection |
| Backend connection | Separate connection | Original connection is passed through |
| Client source IP | Backend generally sees proxy-side connection details unless supported proxy protocol is configured | Preserved |
| Traffic handling | Supported TCP or SSL proxy traffic | Supported TCP, UDP, and IP traffic |
| Common use case | Proxy-based network applications | Applications requiring source IP preservation |

# 🗁 Global vs Regional Load Balancing

Google Cloud load balancers have different geographic scopes.

**Global load balancing**

Global load balancing can distribute traffic across backends in multiple regions.

It is useful for globally distributed applications that need regional failover and traffic distribution.

**Regional load balancing**

Regional load balancing serves backends within a specific region.

It is useful for applications with regional traffic requirements or internal workloads.

| Feature | Global | Regional |
|---|---|---|
| Deployment scope | Multiple regions | One region |
| Backend distribution | Cross-region where supported | Within configured region |
| Typical use case | Global applications | Regional applications |
| Resilience | Can support regional failover | Depends on regional design |

The exact scope and supported backends depend on the selected load balancer product.

# 🗁 Managed Instance Groups as Backends

Managed Instance Groups are commonly used as Compute Engine load balancer backends.

A MIG provides a managed collection of VM instances.

The load balancer distributes traffic across eligible healthy instances.

```mermaid
flowchart TD
    A["Internet"]
    A --> B["External Application Load Balancer"]
    B --> C["Backend Service"]
    C --> D["Managed Instance Group"]
    D --> E["Web VM 1"]
    D --> F["Web VM 2"]
    D --> G["Web VM 3"]
    E --> H["Application"]
    F --> H
    G --> H
```

This architecture combines:

* Load balancing.
* Autoscaling.
* Autohealing.
* Health checks.
* Rolling updates.

# 🗁 Health Checks

Health checks verify whether backend resources can serve traffic.

A health check can monitor a backend using supported protocols such as HTTP, HTTPS, TCP, or other supported health-check protocols.

For example, an HTTP health check can request:

```text
GET /health
```

A healthy application may return:

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

Example health check creation:

```bash
gcloud compute health-checks create http web-health-check \
  --port=80 \
  --request-path=/health
```

Describe the health check:

```bash
gcloud compute health-checks describe web-health-check
```

List health checks:

```bash
gcloud compute health-checks list
```

A health check should verify meaningful application readiness rather than simply checking whether a process is running.

# 🗁 Backend Services

A backend service defines how a load balancer distributes traffic to backend resources.

It can configure:

* Backend groups.
* Health checks.
* Protocol.
* Balancing mode.
* Session affinity.
* Timeout settings.
* Connection draining.
* Backend security policies where supported.

Example:

```bash
gcloud compute backend-services list
```

Describe a backend service:

```bash
gcloud compute backend-services describe BACKEND_SERVICE_NAME \
  --global
```

The scope flag must match the backend service's actual configuration. Regional backend services use the appropriate regional commands and flags.

# 🗁 URL Maps

URL maps define routing rules for Application Load Balancers.

They can route requests based on hostnames and URL paths.

Example:

```text
example.com/
    │
    ├── /api/*       → API Backend
    ├── /admin/*     → Admin Backend
    ├── /images/*    → Image Backend
    └── /*           → Default Web Backend
```

This allows multiple application services to share a load balancer frontend.

Example:

```bash
gcloud compute url-maps list
```

Describe a URL map:

```bash
gcloud compute url-maps describe URL_MAP_NAME \
  --global
```

URL maps are used by supported proxy-based HTTP(S) load balancing configurations.

# 🗁 SSL and HTTPS Configuration

HTTPS load balancing provides encrypted communication between clients and the load balancer.

A typical HTTPS configuration includes:

* Frontend IP address.
* TCP port 443 forwarding rule.
* Target HTTPS proxy.
* SSL certificate.
* URL map.
* Backend service.
* Backend health checks.

```mermaid
flowchart TD
    A["HTTPS Client"]
    A --> B["Frontend IP:443"]
    B --> C["Target HTTPS Proxy"]
    C --> D["SSL Certificate"]
    D --> E["URL Map"]
    E --> F["Backend Service"]
    F --> G["Healthy Backend"]
```

Google Cloud supports Google-managed certificates and supported self-managed certificate configurations.

For production systems, use valid certificates and monitor certificate expiration and renewal status.

# 🗁 Creating a Load Balancer Using the Console

```mermaid
flowchart TD
    A["Google Cloud Console"] --> B["Network Services"]
    B --> C["Load Balancing"]

    C --> D["Create Load Balancer"]
    D --> E["Load Balancer Type"]
    D --> F["Backend Configuration"]
    D --> G["Frontend Configuration"]
    D --> H["Routing Rules"]
    D --> I["Health Checks"]

    E --> J["Application Load Balancer"]
    E --> K["Network Load Balancer"]

    F --> L["Backend Services and Instance Groups"]
    G --> M["IP Address and Ports"]
    H --> N["URL Maps and Routing"]
    I --> O["Backend Health Monitoring"]

    J --> P["Distribute Incoming Traffic"]
    K --> P
    L --> P
    M --> P
    N --> P
    O --> P

    P --> Q["High Availability and Scalability"]
```

A typical Application Load Balancer setup involves:

1. Open Google Cloud Console.
2. Navigate to **Network Services**.
3. Select **Load balancing**.
4. Choose **Create load balancer**.
5. Select the appropriate load balancer category.
6. Select the deployment scope.
7. Configure the frontend.
8. Configure the backend service.
9. Select backend resources.
10. Configure health checks.
11. Configure routing rules.
12. Review the configuration.
13. Create the load balancer.

The available options depend on the selected load balancer type.

# 🗁 Creating a Basic HTTP Load Balancer with Compute Engine

The following example demonstrates a global external Application Load Balancer using a zonal managed instance group as its backend.

It assumes that:

* A Compute Engine project is configured.
* The required APIs are enabled.
* The VM instances run a web application on port 80.
* The managed instance group exists.
* The web application responds successfully to `/health`.

Enable the required API:

```bash
gcloud services enable compute.googleapis.com
```

Create a firewall rule allowing health-check and proxy traffic to the backend.

For a global external Application Load Balancer using the Envoy-based architecture, the health-check and proxy-only source ranges depend on the selected load balancer configuration. Configure the documented Google health-check ranges and the applicable proxy-only subnet or backend connectivity requirements for the chosen architecture.

Create a health check:

```bash
gcloud compute health-checks create http web-health-check \
  --port=80 \
  --request-path=/health
```

Create a backend service:

```bash
gcloud compute backend-services create web-backend-service \
  --protocol=HTTP \
  --port-name=http \
  --health-checks=web-health-check \
  --global
```

Add the managed instance group:

```bash
gcloud compute backend-services add-backend web-backend-service \
  --instance-group=web-mig \
  --instance-group-zone=asia-south1-a \
  --global
```

Create a URL map:

```bash
gcloud compute url-maps create web-url-map \
  --default-service=web-backend-service
```

Create a target HTTP proxy:

```bash
gcloud compute target-http-proxies create web-http-proxy \
  --url-map=web-url-map
```

Reserve a global static IP address:

```bash
gcloud compute addresses create web-lb-ip \
  --global
```

Create a global forwarding rule:

```bash
gcloud compute forwarding-rules create web-http-forwarding-rule \
  --global \
  --target-http-proxy=web-http-proxy \
  --address=web-lb-ip \
  --ports=80
```

Retrieve the reserved IP:

```bash
gcloud compute addresses describe web-lb-ip \
  --global \
  --format="get(address)"
```

After backend health checks pass and routing is configured correctly, test the frontend:

```bash
curl http://LOAD_BALANCER_IP/
```

Replace `LOAD_BALANCER_IP` with the reserved address.

For production deployments, follow the complete setup for the selected Application Load Balancer architecture, including its required firewall rules, proxy-only subnet where applicable, SSL configuration, and backend connectivity.

# 🗁 Session Affinity

Session affinity attempts to direct requests from the same client to the same backend instance.

It can be useful for applications that maintain temporary session information.

However, session affinity should not replace proper distributed session storage.

For scalable applications, store session state in an appropriate shared system such as:

* Memorystore.
* A database.
* A distributed cache.
* Another suitable external state store.

This allows requests to be processed by different instances without depending on local VM memory.

# 🗁 Connection Draining

Connection draining helps preserve existing connections when a backend is removed or becomes unavailable for maintenance.

It allows in-progress requests or connections to complete during supported backend removal and update operations.

This is particularly useful during:

* Rolling deployments.
* Instance replacement.
* Backend maintenance.
* Autoscaling scale-down operations.

The supported behavior and configuration depend on the load balancer and backend type.

# 🗁 Load Balancing and Autoscaling

Load balancing and autoscaling work together.

The load balancer distributes incoming traffic, while the autoscaler adjusts backend capacity.

```mermaid
flowchart TD
    A["Incoming Requests"]
    A --> B["Load Balancer"]
    B --> C["Backend Instances"]
    C --> D["Monitoring Metrics"]
    D --> E["Autoscaler"]
    E --> F{"Demand Change"}
    F -->|"Increase"| G["Add Instances"]
    F -->|"Decrease"| H["Remove Instances"]
    G --> I["Updated Backend Group"]
    H --> I
    I --> B
```

The autoscaler can use CPU utilization, load balancing serving capacity, or supported custom metrics depending on the configuration.

A well-designed architecture should allow sufficient time for new instances to initialize and become healthy before they receive production traffic.

# 🗁 Monitoring Load Balancers

Google Cloud provides monitoring metrics for load balancing resources.

Important metrics include:

* Request count.
* Request latency.
* Backend latency.
* Backend error rate.
* HTTP response codes.
* Backend utilization.
* Healthy and unhealthy backend status.
* Traffic volume.

Monitoring helps identify:

* Overloaded backends.
* Unhealthy instances.
* Application failures.
* Network bottlenecks.
* Incorrect routing.
* Capacity shortages.

Use Cloud Monitoring dashboards and alerting policies to track the load balancer and its backend services.

# 🗁 Load Balancing Security Best Practices

**Use HTTPS**

Encrypt client-to-load-balancer communication with valid TLS certificates.

**Restrict backend access**

Allow traffic only from the required sources and components.

**Use health checks**

Configure meaningful application health endpoints.

**Use appropriate firewall rules**

Allow only the necessary protocols and source ranges.

**Protect backend services**

Avoid exposing backend VM instances directly when traffic should pass through the load balancer.

**Use Cloud Armor where appropriate**

Apply supported security policies to help protect internet-facing applications against common web attacks and unwanted traffic.

**Use IAM least privilege**

Limit who can create, modify, and delete load balancing resources.

**Monitor backend health**

Alert on unhealthy backends, elevated latency, and increased error rates.

**Design for multiple zones**

Use regional MIGs or other supported multi-zone backend configurations where availability requirements justify them.

**Avoid local session dependencies**

Use shared session storage so that backend instances can be replaced or scaled safely.

# 🗁 Practical Lab: Build a Load-Balanced Web Application

In this lab, you will connect an existing Managed Instance Group to an HTTP load balancer.

**Requirements**

* Google Cloud project.
* Compute Engine API enabled.
* A zonal Managed Instance Group.
* VM instances serving HTTP traffic on port 80.
* A working `/health` endpoint.
* Appropriate IAM permissions.
* Firewall configuration for health checks and load balancer traffic.

**Step 1: Verify the Managed Instance Group**

```bash
gcloud compute instance-groups managed list
```

**Step 2: Verify the backend instances**

```bash
gcloud compute instance-groups managed list-instances web-mig \
  --zone=asia-south1-a
```

**Step 3: Create a health check**

```bash
gcloud compute health-checks create http lab-health-check \
  --port=80 \
  --request-path=/health
```

**Step 4: Create a backend service**

```bash
gcloud compute backend-services create lab-backend-service \
  --protocol=HTTP \
  --port-name=http \
  --health-checks=lab-health-check \
  --global
```

**Step 5: Add the MIG backend**

```bash
gcloud compute backend-services add-backend lab-backend-service \
  --instance-group=web-mig \
  --instance-group-zone=asia-south1-a \
  --global
```

**Step 6: Create a URL map**

```bash
gcloud compute url-maps create lab-url-map \
  --default-service=lab-backend-service
```

**Step 7: Create an HTTP proxy**

```bash
gcloud compute target-http-proxies create lab-http-proxy \
  --url-map=lab-url-map
```

**Step 8: Reserve a global IP address**

```bash
gcloud compute addresses create lab-load-balancer-ip \
  --global
```

**Step 9: Create a forwarding rule**

```bash
gcloud compute forwarding-rules create lab-forwarding-rule \
  --global \
  --target-http-proxy=lab-http-proxy \
  --address=lab-load-balancer-ip \
  --ports=80
```

**Step 10: Retrieve the IP address**

```bash
gcloud compute addresses describe lab-load-balancer-ip \
  --global \
  --format="get(address)"
```

**Step 11: Test the load balancer**

```bash
curl http://LOAD_BALANCER_IP/
```

**Step 12: Inspect the backend service**

```bash
gcloud compute backend-services describe lab-backend-service \
  --global
```

**Step 13: Inspect backend health**

```bash
gcloud compute backend-services get-health lab-backend-service \
  --global
```

**Step 14: Clean up the resources**

Delete the forwarding rule:

```bash
gcloud compute forwarding-rules delete lab-forwarding-rule \
  --global
```

Delete the target proxy:

```bash
gcloud compute target-http-proxies delete lab-http-proxy
```

Delete the URL map:

```bash
gcloud compute url-maps delete lab-url-map
```

Delete the backend service:

```bash
gcloud compute backend-services delete lab-backend-service \
  --global
```

Delete the health check:

```bash
gcloud compute health-checks delete lab-health-check
```

Delete the reserved IP:

```bash
gcloud compute addresses delete lab-load-balancer-ip \
  --global
```

**Expected Result**

You should have:

* Connected a Managed Instance Group to a backend service.
* Created a health check.
* Created a URL map and HTTP proxy.
* Reserved a global frontend IP address.
* Created a forwarding rule.
* Tested the load balancer.
* Verified backend health.
* Removed the load balancing resources.

# 🗁 Troubleshooting Common Load Balancing Issues

| Problem | Possible Cause | Solution |
|---|---|---|
| Backend is unhealthy | Health-check endpoint fails | Verify application health and health-check configuration |
| Load balancer returns 502 | Backend connection or application failure | Inspect backend logs and connectivity |
| Load balancer returns 503 | No healthy or available backends | Verify backend health and capacity |
| Requests reach the wrong service | URL map configuration is incorrect | Review host and path routing rules |
| HTTP connection fails | Forwarding rule or firewall issue | Check frontend IP, port, and network rules |
| HTTPS certificate error | Invalid, expired, or incorrectly configured certificate | Verify certificate configuration |
| High request latency | Backend overload or application bottleneck | Inspect backend utilization and application metrics |
| Uneven traffic distribution | Backend configuration or capacity differences | Review balancing mode and backend capacity |
| New instances receive no traffic | Health checks have not passed | Verify instance readiness and health-check access |
| Client IP is not available to application | Proxy or connection handling behavior | Review supported client IP forwarding mechanisms |

# 🗁 Knowledge Check

1. What is Google Cloud Load Balancing?
2. Why is load balancing important for scalable applications?
3. What is the difference between Layer 4 and Layer 7 load balancing?
4. What is an Application Load Balancer?
5. What is the difference between external and internal load balancing?
6. What is the difference between proxy and passthrough Network Load Balancers?
7. What is the purpose of a forwarding rule?
8. What is a backend service?
9. What is the purpose of a URL map?
10. Why are health checks important?
11. How do Managed Instance Groups integrate with load balancers?
12. What is session affinity?
13. What is connection draining?
14. How does autoscaling complement load balancing?
15. How can Cloud Armor help protect an application?

# 🗁 Official Documentation

* [Google Cloud Load Balancing Documentation](https://cloud.google.com/load-balancing/docs)
* [Load Balancing Overview](https://cloud.google.com/load-balancing/docs/load-balancing-overview)
* [Application Load Balancers](https://cloud.google.com/load-balancing/docs/https)
* [Network Load Balancers](https://cloud.google.com/load-balancing/docs/network)
* [Backend Services](https://cloud.google.com/load-balancing/docs/backend-service)
* [Health Checks](https://cloud.google.com/load-balancing/docs/health-checks)
* [URL Maps](https://cloud.google.com/load-balancing/docs/url-map)
* [Cloud Armor](https://cloud.google.com/armor/docs)
* [Load Balancing Monitoring](https://cloud.google.com/load-balancing/docs/metrics)
