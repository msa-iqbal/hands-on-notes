# Google Cloud Load Balancing

Google Cloud Load Balancing distributes incoming network traffic across multiple backend resources to improve application availability, scalability, performance, and reliability.

Instead of sending every client request to a single server, a load balancer distributes traffic among healthy backend instances or services.

Google Cloud provides managed load-balancing services for HTTP(S), TCP, SSL, and UDP traffic.

These services support global and regional architectures, internal and external access, and different application protocols.

Load balancing is an essential component of highly available cloud applications because it helps prevent individual servers from becoming overloaded and allows applications to continue operating when backend resources become unhealthy.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Understand load balancing concepts.
* Explain how Google Cloud Load Balancing works.
* Differentiate global and regional load balancing.
* Understand external and internal load balancers.
* Compare Application Load Balancers and Network Load Balancers.
* Understand backend services and backend types.
* Configure health checks.
* Understand URL maps and target proxies.
* Configure a basic HTTP load balancer.
* Understand session affinity and connection draining.
* Monitor and troubleshoot load balancers.
* Apply production load-balancing best practices.

# 🗁 What Is Load Balancing?

Load balancing is the process of distributing incoming traffic across multiple backend resources.

A backend can be:

* Compute Engine virtual machines.
* Managed instance groups.
* Network endpoint groups.
* Google Kubernetes Engine workloads.
* Serverless services.
* Other supported backend resources.

Example:

```mermaid
flowchart TD
    A["Clients"]
    A --> B["Google Cloud Load Balancer"]
    B --> C["Backend VM 1"]
    B --> D["Backend VM 2"]
    B --> E["Backend VM 3"]
    C --> F["Application"]
    D --> F
    E --> F
```

The load balancer receives client traffic and selects an appropriate healthy backend according to its configuration.

# 🗁 Why Load Balancing Is Important

Load balancing provides several benefits.

**High availability**

Traffic can be directed to healthy backends when another backend becomes unhealthy.

**Scalability**

New backend instances can be added to handle increased traffic.

**Performance**

Requests can be distributed across multiple resources to reduce individual backend load.

**Fault tolerance**

The failure of one backend does not necessarily make the entire application unavailable.

**Centralized traffic management**

Applications can expose a common frontend address while backend infrastructure changes independently.

**Security**

Load balancers can integrate with TLS certificates, Cloud Armor, and other security services depending on the load-balancer type.

# 🗁 Google Cloud Load Balancing Architecture

A typical load-balancing architecture includes:

| Component | Purpose |
|---|---|
| Frontend | Receives incoming traffic |
| Forwarding rule | Defines the frontend IP address and protocol |
| Target proxy | Handles the appropriate client protocol |
| URL map | Routes HTTP(S) requests |
| Backend service | Defines backend resources and policies |
| Backend | Processes application requests |
| Health check | Determines backend health |

A simplified Application Load Balancer request flow:

```mermaid
flowchart TD
    A["Client"]
    A --> B["Frontend IP Address"]
    B --> C["Forwarding Rule"]
    C --> D["Target HTTP or HTTPS Proxy"]
    D --> E["URL Map"]
    E --> F["Backend Service"]
    F --> G["Healthy Backend"]
```

The exact resource architecture depends on the load-balancer type.

# 🗁 Types of Google Cloud Load Balancers

Google Cloud load balancers are categorized according to application protocol, network layer, traffic scope, and accessibility.

Important categories include:

* Application Load Balancers.
* Network Load Balancers.
* External load balancers.
* Internal load balancers.
* Global load balancers.
* Regional load balancers.

# 🗁 Application Load Balancer

An Application Load Balancer operates at Layer 7 of the OSI model.

It understands HTTP and HTTPS traffic and can make routing decisions using application-level information.

Supported routing capabilities include:

* Host-based routing.
* Path-based routing.
* URL redirection.
* Traffic splitting.
* Header-based routing where supported.
* Backend selection.

Example:

```text
example.com/api/*
    → API Backend

example.com/admin/*
    → Admin Backend

example.com/*
    → Frontend Backend
```

Application Load Balancers are suitable for web applications, APIs, microservices, and HTTP-based workloads.

# 🗁 Network Load Balancer

Network Load Balancers operate at Layer 4 of the OSI model.

They handle network traffic using transport-layer information such as IP addresses, ports, and protocols.

They are commonly used for:

* TCP applications.
* UDP applications.
* Non-HTTP services.
* Applications requiring network-level traffic distribution.
* Workloads requiring specific network connection behavior.

Google Cloud provides different Network Load Balancer implementations, including passthrough and proxy-based load balancing.

# 🗁 External Load Balancer

An external load balancer receives traffic from clients outside the VPC network.

Typical use cases include:

* Public websites.
* Internet-facing APIs.
* Public application endpoints.
* Customer-facing services.

Example:

```mermaid
flowchart LR
    A["Internet Clients"]
    A --> B["External Load Balancer"]
    B --> C["Backend Services"]
    C --> D["Private VPC Resources"]
```

External load balancers can be global or regional depending on the product configuration.

# 🗁 Internal Load Balancer

An internal load balancer provides access to backend services through internal network addresses.

It is commonly used for communication between services within private network environments.

Example:

```mermaid
flowchart TD
    A["Frontend Service"]
    A --> B["Internal Load Balancer"]
    B --> C["Backend Service 1"]
    B --> D["Backend Service 2"]
    C --> E["Database or Application Tier"]
    D --> E
```

Typical use cases include:

* Internal APIs.
* Private application services.
* Microservice communication.
* Enterprise application architectures.
* Hybrid cloud applications.

# 🗁 Global vs Regional Load Balancing

Google Cloud supports global and regional load-balancing architectures.

| Feature | Global | Regional |
|---|---|---|
| Scope | Multiple regions | One region |
| Typical use | Global applications | Regional applications |
| Backend placement | Supported backends across regions | Regional backend resources |
| Availability strategy | Multi-region architecture | Regional architecture |
| Common use | Global web applications | Internal or regional services |

Global availability depends on the selected load-balancer product and supported backend types.

Regional load balancing is useful when application traffic and resources must remain within a specific region.

# 🗁 Load Balancer Classification

The following table summarizes important load-balancer categories.

| Load Balancer | Layer | Typical Protocol | Accessibility |
|---|---|---|---|
| External Application Load Balancer | Layer 7 | HTTP/HTTPS | Public |
| Internal Application Load Balancer | Layer 7 | HTTP/HTTPS | Private |
| External proxy Network Load Balancer | Layer 4 | TCP/SSL | Public |
| Internal proxy Network Load Balancer | Layer 4 | TCP | Private |
| External passthrough Network Load Balancer | Layer 4 | TCP/UDP and supported protocols | Public |
| Internal passthrough Network Load Balancer | Layer 4 | TCP/UDP and supported protocols | Private |

The exact supported configurations depend on the load-balancer product and deployment mode.

# 🗁 HTTP Load Balancing

HTTP load balancing distributes HTTP requests across application backends.

It can use request information to select a backend.

Example:

```mermaid
flowchart TD
    A["HTTP Client"]
    A --> B["HTTP Load Balancer"]
    B --> C{"Request Path"}
    C -->|"/api"| D["API Backend"]
    C -->|"/admin"| E["Admin Backend"]
    C -->|"/"| F["Frontend Backend"]
```

HTTP load balancing is useful when different application components are hosted separately.

# 🗁 HTTPS Load Balancing

HTTPS load balancing handles encrypted HTTP traffic using TLS.

A typical HTTPS architecture includes:

* Frontend IP address.
* SSL certificate.
* Target HTTPS proxy.
* URL map.
* Backend service.
* Healthy backend resources.

Example:

```mermaid
flowchart TD
    A["HTTPS Client"]
    A --> B["TLS Termination"]
    B --> C["HTTPS Load Balancer"]
    C --> D["Backend Service"]
    D --> E["Application Servers"]
```

TLS termination allows the load balancer to handle client-side encryption.

The connection between the load balancer and backend can use HTTP or HTTPS depending on backend protocol configuration and security requirements.

# 🗁 Forwarding Rules

A forwarding rule defines the frontend address and traffic configuration for a load balancer.

Important properties include:

* IP address.
* IP protocol.
* Port configuration.
* Network or region association.
* Target resource.

Example:

```bash
gcloud compute forwarding-rules list
```

Inspect a forwarding rule:

```bash
gcloud compute forwarding-rules describe FORWARDING_RULE_NAME \
  --region=asia-south1
```

The appropriate command and scope depend on whether the forwarding rule is regional or global.

# 🗁 Target Proxies

Target proxies receive traffic from forwarding rules and connect it to the appropriate routing configuration.

Common target proxy types include:

* Target HTTP proxy.
* Target HTTPS proxy.
* Target SSL proxy.
* Target TCP proxy.

An HTTPS load balancer uses a target HTTPS proxy to manage client-side TLS configuration and connect to its URL map.

# 🗁 URL Maps

URL maps define how HTTP(S) requests are routed to backend services.

Routing can be based on:

* Hostnames.
* URL paths.
* Request headers.
* Other supported matching conditions.

Example:

```text
api.example.com
    → api-backend

admin.example.com
    → admin-backend

www.example.com
    → frontend-backend
```

URL maps help implement application routing without requiring separate public IP addresses for every application component.

# 🗁 Backend Services

A backend service defines how traffic is distributed to backend resources.

Important configuration properties include:

* Backend groups.
* Health checks.
* Backend protocol.
* Balancing mode.
* Timeout settings.
* Session affinity.
* Connection draining.
* Logging configuration.

Backend services are central to many Google Cloud load-balancing architectures.

# 🗁 Backend Types

Google Cloud supports several backend types depending on the load-balancer product.

Common examples include:

| Backend Type | Description |
|---|---|
| Managed instance group | Group of Compute Engine instances managed together |
| Unmanaged instance group | Collection of individually managed VM instances |
| Zonal NEG | Network endpoints in a zone |
| Serverless NEG | Serverless service endpoints |
| Internet NEG | External internet endpoints where supported |
| Hybrid NEG | Endpoints in external or hybrid environments where supported |

Backend compatibility varies by load-balancer type.

# 🗁 Health Checks

Health checks determine whether backend resources are healthy enough to receive traffic.

A health check periodically probes a backend using a configured protocol and port.

Supported health-check protocols include:

* HTTP.
* HTTPS.
* HTTP/2.
* TCP.
* SSL.
* UDP.
* gRPC.

The supported protocols depend on the load-balancer and backend configuration.

Example health-check architecture:

```mermaid
flowchart TD
    A["Health Check System"]
    A --> B["Backend VM 1"]
    A --> C["Backend VM 2"]
    A --> D["Backend VM 3"]
    B --> E["Healthy"]
    C --> F["Unhealthy"]
    D --> G["Healthy"]
    E --> H["Receive Traffic"]
    F --> I["Removed from Eligible Backends"]
    G --> H
```

An unhealthy backend is generally excluded from normal traffic distribution when the load balancer has healthy alternatives.

# 🗁 Creating a Health Check

Create an HTTP health check:

```bash
gcloud compute health-checks create http web-health-check \
  --port=80 \
  --request-path=/
```

Inspect it:

```bash
gcloud compute health-checks describe web-health-check
```

List health checks:

```bash
gcloud compute health-checks list
```

Health-check firewall access must also be configured where required by the selected load-balancer architecture.

# 🗁 Health Check Configuration

Important health-check properties include:

| Property | Description |
|---|---|
| Protocol | HTTP, HTTPS, TCP, or another supported protocol |
| Port | Destination port |
| Request path | HTTP endpoint to probe |
| Check interval | Time between checks |
| Timeout | Maximum response time |
| Healthy threshold | Successful checks required |
| Unhealthy threshold | Failed checks required |

Health checks should test application readiness rather than merely checking whether a VM is running.

# 🗁 Session Affinity

Session affinity attempts to direct related client requests to the same backend.

This is useful for applications that temporarily maintain user session information on individual backend instances.

However, applications should preferably use shared session storage or stateless application architecture.

Session affinity does not guarantee permanent backend assignment.

# 🗁 Connection Draining

Connection draining helps preserve active connections when a backend is removed or taken out of service.

It allows existing connections to complete within a configured period where supported.

Common use cases include:

* Rolling application deployments.
* Backend maintenance.
* Managed instance group updates.
* Scaling operations.

Connection draining reduces disruption during backend changes.

# 🗁 Autoscaling and Load Balancing

Load balancing and autoscaling work together.

A load balancer distributes incoming traffic, while an autoscaler adjusts backend capacity according to configured metrics and policies.

Example:

```mermaid
flowchart TD
    A["Incoming Traffic"]
    A --> B["Load Balancer"]
    B --> C["Managed Instance Group"]
    C --> D["VM 1"]
    C --> E["VM 2"]
    C --> F["VM 3"]
    C --> G["Autoscaler"]
    G --> H["Monitoring Metrics"]
    H --> G
    G --> C
```

When demand increases, the autoscaler can add instances.

When demand decreases, it can remove instances according to scaling policies.

# 🗁 Cloud Armor Integration

Cloud Armor provides application and network protection capabilities for supported Google Cloud load balancers.

Depending on the configuration, it can help protect applications against:

* Common web application attacks.
* Malicious traffic.
* IP-based access patterns.
* Distributed denial-of-service attacks.
* Automated malicious requests.

Cloud Armor security policies can be associated with supported backend services.

It should be considered an additional security layer rather than a replacement for application authentication, authorization, or secure coding.

# 🗁 Creating a Basic HTTP Load Balancer

A basic HTTP load balancer can distribute requests across Compute Engine instances in a managed instance group.

The following example uses a regional managed instance group and a global external Application Load Balancer with a global backend service.

**Step 1: Set the project**

```bash
gcloud config set project YOUR_PROJECT_ID
```

**Step 2: Enable Compute Engine API**

```bash
gcloud services enable compute.googleapis.com
```

**Step 3: Create an instance template**

```bash
gcloud compute instance-templates create web-template \
  --machine-type=e2-medium \
  --network=default \
  --tags=lb-web \
  --image-family=debian-12 \
  --image-project=debian-cloud \
  --metadata=startup-script='#!/bin/bash
apt-get update
apt-get install -y nginx
systemctl enable nginx
systemctl start nginx'
```

**Step 4: Create a managed instance group**

```bash
gcloud compute instance-groups managed create web-mig \
  --template=web-template \
  --size=2 \
  --zone=asia-south1-a
```

**Step 5: Configure named ports**

```bash
gcloud compute instance-groups managed set-named-ports web-mig \
  --named-ports=http:80 \
  --zone=asia-south1-a
```

**Step 6: Create a health check**

```bash
gcloud compute health-checks create http web-health-check \
  --port=80
```

**Step 7: Create a firewall rule for load-balancer health checks**

For this example, the firewall rule permits HTTP traffic from the documented Google Cloud health-check and load-balancer probe source ranges.

```bash
gcloud compute firewall-rules create allow-lb-health-checks \
  --network=default \
  --direction=INGRESS \
  --action=ALLOW \
  --rules=tcp:80 \
  --source-ranges=35.191.0.0/16,130.211.0.0/22 \
  --target-tags=lb-web
```

For production, verify the required source ranges for the selected load-balancer architecture.

**Step 8: Create a backend service**

```bash
gcloud compute backend-services create web-backend \
  --global \
  --protocol=HTTP \
  --health-checks=web-health-check \
  --port-name=http
```

**Step 9: Attach the managed instance group**

```bash
gcloud compute backend-services add-backend web-backend \
  --global \
  --instance-group=web-mig \
  --instance-group-zone=asia-south1-a
```

**Step 10: Create a URL map**

```bash
gcloud compute url-maps create web-map \
  --default-service=web-backend
```

**Step 11: Create an HTTP target proxy**

```bash
gcloud compute target-http-proxies create web-http-proxy \
  --url-map=web-map
```

**Step 12: Reserve a global external IP address**

```bash
gcloud compute addresses create web-lb-ip \
  --global \
  --ip-version=IPV4
```

Inspect the address:

```bash
gcloud compute addresses describe web-lb-ip \
  --global
```

**Step 13: Create a global forwarding rule**

```bash
gcloud compute forwarding-rules create web-http-forwarding-rule \
  --global \
  --target-http-proxy=web-http-proxy \
  --address=web-lb-ip \
  --ports=80
```

**Step 14: Test the load balancer**

Retrieve the frontend IP address:

```bash
gcloud compute addresses describe web-lb-ip \
  --global \
  --format="get(address)"
```

Test the endpoint:

```bash
curl http://LOAD_BALANCER_IP
```

The load balancer should distribute HTTP requests to healthy backend instances.

# 🗁 Inspecting Load Balancer Resources

List backend services:

```bash
gcloud compute backend-services list
```

Inspect the backend service:

```bash
gcloud compute backend-services describe web-backend \
  --global
```

List URL maps:

```bash
gcloud compute url-maps list
```

List target HTTP proxies:

```bash
gcloud compute target-http-proxies list
```

List forwarding rules:

```bash
gcloud compute forwarding-rules list
```

Inspect managed instance group health:

```bash
gcloud compute instance-groups managed list-instances web-mig \
  --zone=asia-south1-a
```

These commands help administrators inspect the load-balancer configuration and backend state.

# 🗁 Configuring HTTPS Load Balancing

HTTPS load balancing requires an appropriate SSL certificate configuration.

Google Cloud supports different certificate management approaches, including:

* Google-managed SSL certificates.
* Self-managed SSL certificates.
* Certificate Manager integrations where supported.

A typical HTTPS architecture is:

```mermaid
flowchart TD
    A["HTTPS Client"]
    A --> B["Global Forwarding Rule"]
    B --> C["Target HTTPS Proxy"]
    C --> D["TLS Certificate"]
    C --> E["URL Map"]
    E --> F["Backend Service"]
    F --> G["Application Backends"]
```

The target HTTPS proxy references the SSL certificate configuration and URL map.

HTTPS should be used for public applications that transmit sensitive or authenticated information.

# 🗁 Creating a Google-Managed SSL Certificate

Create a managed certificate:

```bash
gcloud compute ssl-certificates create web-managed-cert \
  --domains=example.com \
  --global
```

The domain must be controlled by you and configured to point to the load balancer.

Managed certificate provisioning requires successful domain validation and may take time.

Inspect the certificate:

```bash
gcloud compute ssl-certificates describe web-managed-cert \
  --global
```

The certificate must reach an active state before HTTPS traffic can be served reliably.

# 🗁 Load Balancer Monitoring

Google Cloud provides monitoring and logging capabilities for supported load balancers.

Important monitoring areas include:

* Request count.
* Backend latency.
* Total latency.
* Backend health.
* Error responses.
* Traffic distribution.
* Connection count.
* Backend utilization.

Monitoring helps identify application bottlenecks and backend failures.

# 🗁 Load Balancer Logging

HTTP(S) load balancers can produce request logs through Cloud Logging when logging is enabled on the backend service.

Inspect logs using the Logs Explorer.

Useful investigation fields include:

* Request URL.
* HTTP response status.
* Backend service.
* Backend instance or endpoint.
* Client IP address.
* Latency.
* Cache behavior where applicable.

Example query:

```text
resource.type="http_load_balancer"
```

The exact log resource and available fields depend on the load-balancer type.

# 🗁 Troubleshooting Load Balancers

When a load balancer fails to serve traffic, inspect its resources systematically.

Important checks include:

1. Verify the frontend IP address.
2. Confirm the forwarding rule configuration.
3. Inspect the target proxy.
4. Verify the URL map.
5. Inspect the backend service.
6. Confirm that backends are attached.
7. Check backend health.
8. Verify health-check configuration.
9. Inspect firewall permissions for health-check probes.
10. Confirm that the application listens on the configured port.
11. Check application logs.
12. Review load-balancer request logs.
13. Inspect DNS records.
14. Verify TLS certificate status for HTTPS services.
15. Check IAM permissions and quotas.

# 🗁 Common Load Balancer Problems

| Problem | Possible Cause | Solution |
|---|---|---|
| HTTP 502 | Backend connection failure | Inspect backend service and application |
| HTTP 503 | No healthy backend or unavailable service | Review backend health |
| HTTP 404 | Incorrect URL map or application route | Inspect routing configuration |
| Backend unhealthy | Health-check failure | Verify health endpoint and firewall |
| HTTPS certificate error | Certificate provisioning or domain issue | Inspect certificate status and DNS |
| Traffic reaches only one backend | Backend configuration or distribution behavior | Inspect backend health and balancing settings |
| Frontend IP unreachable | Forwarding rule or firewall issue | Inspect frontend and network configuration |
| Requests time out | Backend latency or connectivity problem | Inspect application and network metrics |

# 🗁 Production Best Practices

* Use multiple backend instances for important applications.
* Deploy backends across multiple zones where supported.
* Use regional or global load balancing according to availability requirements.
* Configure meaningful health checks.
* Test health endpoints independently.
* Use HTTPS for public applications.
* Prefer Google-managed certificates when suitable.
* Use Cloud Armor for supported application protection.
* Enable request logging for important services.
* Monitor backend health and request latency.
* Configure autoscaling for variable traffic.
* Use connection draining for maintenance and rolling updates.
* Avoid keeping critical session state only on individual backend instances.
* Use managed instance groups for VM-based scalable applications.
* Separate frontend, application, and database responsibilities.
* Use infrastructure-as-code for repeatable deployments.
* Test failover and backend replacement behavior.
* Review load-balancer quotas and regional capacity requirements.

# 🗁 Practical Lab: Deploy an HTTP Load Balancer

In this lab, you will deploy a basic global external HTTP Application Load Balancer using a managed instance group.

**Requirements**

* Google Cloud project.
* Google Cloud CLI.
* Compute Engine API enabled.
* Appropriate IAM permissions.
* A domain is not required for the HTTP portion of this lab.

**Step 1: Set the project**

```bash
gcloud config set project YOUR_PROJECT_ID
```

**Step 2: Enable the API**

```bash
gcloud services enable compute.googleapis.com
```

**Step 3: Create an instance template**

```bash
gcloud compute instance-templates create lab-web-template \
  --machine-type=e2-medium \
  --network=default \
  --tags=lab-web \
  --image-family=debian-12 \
  --image-project=debian-cloud \
  --metadata=startup-script='#!/bin/bash
apt-get update
apt-get install -y nginx
echo "Hello from Google Cloud Load Balancer" > /var/www/html/index.html
systemctl enable nginx
systemctl start nginx'
```

**Step 4: Create a managed instance group**

```bash
gcloud compute instance-groups managed create lab-web-mig \
  --template=lab-web-template \
  --size=2 \
  --zone=asia-south1-a
```

**Step 5: Configure the named port**

```bash
gcloud compute instance-groups managed set-named-ports lab-web-mig \
  --named-ports=http:80 \
  --zone=asia-south1-a
```

**Step 6: Create a health check**

```bash
gcloud compute health-checks create http lab-web-health-check \
  --port=80 \
  --request-path=/
```

**Step 7: Allow health-check traffic**

```bash
gcloud compute firewall-rules create lab-allow-health-checks \
  --network=default \
  --direction=INGRESS \
  --action=ALLOW \
  --rules=tcp:80 \
  --source-ranges=35.191.0.0/16,130.211.0.0/22 \
  --target-tags=lab-web
```

**Step 8: Create the backend service**

```bash
gcloud compute backend-services create lab-web-backend \
  --global \
  --protocol=HTTP \
  --health-checks=lab-web-health-check \
  --port-name=http
```

**Step 9: Add the managed instance group**

```bash
gcloud compute backend-services add-backend lab-web-backend \
  --global \
  --instance-group=lab-web-mig \
  --instance-group-zone=asia-south1-a
```

**Step 10: Create the URL map**

```bash
gcloud compute url-maps create lab-web-map \
  --default-service=lab-web-backend
```

**Step 11: Create the target HTTP proxy**

```bash
gcloud compute target-http-proxies create lab-web-http-proxy \
  --url-map=lab-web-map
```

**Step 12: Reserve a global IP address**

```bash
gcloud compute addresses create lab-web-lb-ip \
  --global \
  --ip-version=IPV4
```

**Step 13: Create the forwarding rule**

```bash
gcloud compute forwarding-rules create lab-web-forwarding-rule \
  --global \
  --target-http-proxy=lab-web-http-proxy \
  --address=lab-web-lb-ip \
  --ports=80
```

**Step 14: Retrieve the load balancer IP**

```bash
gcloud compute addresses describe lab-web-lb-ip \
  --global \
  --format="get(address)"
```

**Step 15: Test the application**

```bash
curl http://LOAD_BALANCER_IP
```

Expected response:

```text
Hello from Google Cloud Load Balancer
```

**Step 16: Inspect backend health**

```bash
gcloud compute backend-services get-health lab-web-backend \
  --global
```

Verify that the backend instances become healthy.

**Step 17: Clean up**

Delete the forwarding rule:

```bash
gcloud compute forwarding-rules delete lab-web-forwarding-rule \
  --global
```

Delete the target proxy:

```bash
gcloud compute target-http-proxies delete lab-web-http-proxy
```

Delete the URL map:

```bash
gcloud compute url-maps delete lab-web-map
```

Delete the backend service:

```bash
gcloud compute backend-services delete lab-web-backend \
  --global
```

Delete the health check:

```bash
gcloud compute health-checks delete lab-web-health-check
```

Delete the firewall rule:

```bash
gcloud compute firewall-rules delete lab-allow-health-checks
```

Delete the managed instance group:

```bash
gcloud compute instance-groups managed delete lab-web-mig \
  --zone=asia-south1-a
```

Delete the instance template:

```bash
gcloud compute instance-templates delete lab-web-template
```

Delete the reserved global IP:

```bash
gcloud compute addresses delete lab-web-lb-ip \
  --global
```

**Expected Result**

You should have:

* Created a Compute Engine instance template.
* Deployed a managed instance group.
* Configured named ports.
* Created a health check.
* Configured firewall access for health checks.
* Created a backend service.
* Created a URL map.
* Configured a target HTTP proxy.
* Reserved a global frontend IP.
* Created a forwarding rule.
* Tested HTTP traffic through the load balancer.
* Inspected backend health.
* Cleaned up the lab resources.

# 🗁 Knowledge Check

1. What is load balancing?
2. Why is load balancing important in cloud environments?
3. What is the difference between Layer 4 and Layer 7 load balancing?
4. What is an Application Load Balancer?
5. What is a Network Load Balancer?
6. What is the difference between internal and external load balancing?
7. What is the difference between global and regional load balancing?
8. What is a forwarding rule?
9. What is a target proxy?
10. What is a URL map?
11. What is a backend service?
12. What is a managed instance group?
13. What is a Network Endpoint Group?
14. What is the purpose of health checks?
15. What happens when a backend becomes unhealthy?
16. What is session affinity?
17. What is connection draining?
18. How does autoscaling work with load balancing?
19. What is Cloud Armor?
20. How does HTTPS load balancing handle TLS?
21. What are Google-managed SSL certificates?
22. How can load-balancer logs help troubleshoot problems?
23. What causes HTTP 502 and HTTP 503 responses?
24. Why should backends be distributed across multiple zones?
25. Which load-balancing practices are important for production applications?

# 🗁 Official Documentation

* [Google Cloud Load Balancing Overview](https://cloud.google.com/load-balancing/docs/load-balancing-overview)
* [Application Load Balancers](https://cloud.google.com/load-balancing/docs/https)
* [Network Load Balancers](https://cloud.google.com/load-balancing/docs/network)
* [Internal Load Balancing](https://cloud.google.com/load-balancing/docs/internal)
* [External Load Balancing](https://cloud.google.com/load-balancing/docs)
* [Backend Services](https://cloud.google.com/load-balancing/docs/backend-service)
* [Health Checks](https://cloud.google.com/load-balancing/docs/health-check-concepts)
* [URL Maps](https://cloud.google.com/load-balancing/docs/url-map)
* [Managed Instance Groups](https://cloud.google.com/compute/docs/instance-groups)
* [SSL Certificates](https://cloud.google.com/load-balancing/docs/ssl-certificates)
* [Cloud Armor](https://cloud.google.com/armor/docs)
* [Load Balancer Logging](https://cloud.google.com/load-balancing/docs/https/https-logging-monitoring)
* [Google Cloud CLI Load Balancing Commands](https://cloud.google.com/sdk/gcloud/reference/compute)
