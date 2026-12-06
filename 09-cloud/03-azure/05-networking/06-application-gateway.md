# Azure Application Gateway

Azure Application Gateway is a managed web traffic load-balancing service that operates at Layer 7 of the OSI model.

Unlike Azure Load Balancer, which distributes TCP and UDP network flows, Application Gateway understands HTTP and HTTPS requests. It can make routing decisions based on application-level information such as:

* Hostnames.
* URL paths.
* HTTP headers.
* Request and response behavior.
* TLS configuration.

Application Gateway is commonly used to publish web applications securely, distribute HTTP traffic across backend servers, terminate TLS connections, and protect applications with Web Application Firewall (WAF).

Common use cases include:

* Hosting multiple websites behind one public IP address.
* Routing requests to different backend services based on URL paths.
* Performing TLS termination.
* Protecting web applications using WAF.
* Supporting multi-site hosting.
* Routing traffic to containerized applications.
* Implementing centralized web application ingress.

# 🗁 What Is Azure Application Gateway?

Application Gateway is a regional Layer 7 application delivery service.

It receives HTTP or HTTPS requests through a frontend listener and forwards matching requests to configured backend targets.

A typical Application Gateway configuration contains:

* Frontend IP configuration.
* Frontend port.
* Listener.
* Routing rule.
* Backend pool.
* Backend HTTP settings.
* Health probe.
* Optional rewrite rules.
* Optional Web Application Firewall policy.

```mermaid
flowchart TD
    Client["Web Client"]
    PublicIP["Public Frontend IP"]
    Listener["HTTPS Listener"]
    Rule["Routing Rule"]
    Gateway["Application Gateway"]
    Pool["Backend Pool"]
    VM1["Web Server 1"]
    VM2["Web Server 2"]
    VM3["Web Server 3"]

    Client --> PublicIP
    PublicIP --> Listener
    Listener --> Rule
    Rule --> Gateway
    Gateway --> Pool
    Pool --> VM1
    Pool --> VM2
    Pool --> VM3
```

# 🗁 Why Application Gateway Is Important

Application Gateway provides application-aware traffic management for web workloads.

**Layer 7 Routing**

Routes HTTP and HTTPS requests based on hostnames, paths, and other supported request characteristics.

**TLS Termination**

Decrypts incoming HTTPS traffic at the gateway and can establish a separate encrypted connection to backend servers.

**Web Application Firewall**

Provides protection against common web application attacks through WAF capabilities.

**Multi-Site Hosting**

Hosts multiple websites using different hostnames and listeners.

**Backend Health Monitoring**

Continuously checks backend targets and routes traffic according to their health.

**Centralized Application Delivery**

Provides a common entry point for multiple web applications and services.

# 🗁 Application Gateway Architecture

A typical architecture contains several components working together.

```mermaid
flowchart TD
    Internet["Internet"]
    Frontend["Frontend IP"]
    Listener["HTTPS Listener"]
    WAF["Web Application Firewall"]
    Rule["Routing Rule"]
    Backend["Backend Pool"]
    Web1["Web Application 1"]
    Web2["Web Application 2"]
    API["API Service"]

    Internet --> Frontend
    Frontend --> Listener
    Listener --> WAF
    WAF --> Rule
    Rule --> Backend
    Backend --> Web1
    Backend --> Web2
    Backend --> API
```

The WAF component is optional. It is available when Application Gateway is deployed with a supported WAF configuration.

# 🗁 Application Gateway Components

The main components of Application Gateway are described below.

| Component | Purpose |
|---|---|
| Frontend IP | Entry point for incoming traffic |
| Frontend port | Port receiving client connections |
| Listener | Accepts requests using protocol, port, and hostname configuration |
| Routing rule | Connects listeners to backend routing behavior |
| Backend pool | Contains application backend targets |
| Backend HTTP settings | Defines how the gateway communicates with backends |
| Health probe | Checks backend availability |
| Rewrite rule | Modifies supported HTTP request or response headers |
| WAF policy | Applies web application security rules |

# 🗁 Frontend IP Configuration

The frontend IP configuration defines the IP address through which clients access Application Gateway.

Application Gateway supports:

* Public frontend IP addresses.
* Private frontend IP addresses.

A gateway can be configured with public and private frontend connectivity where supported by its configuration.

Example:

```text
Application Gateway: agw-production

Frontend Configuration:
  Public IP: pip-agw
  Private IP: 10.130.1.10
```

A public frontend is typically used for internet-facing websites.

A private frontend is used for internal applications and private network access.

# 🗁 Listeners

A listener receives incoming client requests.

It defines how Application Gateway recognizes traffic based on:

* Frontend IP configuration.
* Frontend port.
* HTTP or HTTPS protocol.
* Hostname configuration when applicable.
* TLS certificate for HTTPS listeners.

Example:

```text
Listener Name: listener-https
Protocol: HTTPS
Port: 443
Hostname: app.example.com
Certificate: cert-app
```

A listener can be configured for a specific hostname or multiple hostnames, depending on the listener type.

# 🗁 Basic and Multi-Site Listeners

Application Gateway supports different listener configurations.

**Basic Listener**

A basic listener receives traffic without hostname-based multi-site matching.

It is useful for applications that use a dedicated listener and routing rule.

**Multi-Site Listener**

A multi-site listener matches incoming requests using hostnames.

It enables multiple websites to share one Application Gateway frontend IP address.

Example:

```text
app.example.com
api.example.com
admin.example.com
```

Each hostname can be associated with its own listener and routing rule.

```mermaid
flowchart TD
    Client["Client Requests"]
    Gateway["Application Gateway"]
    Listener1["app.example.com"]
    Listener2["api.example.com"]
    Listener3["admin.example.com"]
    App["Web Application"]
    API["API Service"]
    Admin["Admin Application"]

    Client --> Gateway
    Gateway --> Listener1
    Gateway --> Listener2
    Gateway --> Listener3
    Listener1 --> App
    Listener2 --> API
    Listener3 --> Admin
```

# 🗁 Backend Pools

A backend pool contains the destinations that receive requests from Application Gateway.

Supported backend targets include:

* Virtual machines.
* Virtual machine scale sets.
* IP addresses.
* Fully qualified domain names.
* Supported Azure application endpoints.

Example:

```text
Backend Pool: pool-web

Backend Targets:
  10.130.2.4
  10.130.2.5
  10.130.2.6
```

Another pool can contain API service endpoints:

```text
Backend Pool: pool-api

Backend Targets:
  10.130.3.4
  10.130.3.5
```

Different listeners and routing rules can direct traffic to different backend pools.

# 🗁 Backend HTTP Settings

Backend HTTP settings define how Application Gateway communicates with backend targets.

Important properties include:

* Backend protocol.
* Backend port.
* Request timeout.
* Cookie-based affinity.
* Connection draining.
* Hostname configuration.
* Backend certificate validation settings.

Example:

```text
Setting Name: setting-web

Protocol: HTTPS
Port: 443
Request Timeout: 30 seconds
Cookie Affinity: Disabled
```

Backend HTTP settings are associated with routing rules and backend pools.

# 🗁 Health Probes

Health probes monitor backend availability.

Application Gateway uses probe results to determine whether a backend target is healthy enough to receive new requests.

Probe configuration can include:

* Protocol.
* Hostname.
* Port.
* Path.
* Interval.
* Timeout.
* Unhealthy threshold.
* Expected status codes.

Example:

```text
Probe Name: probe-web

Protocol: HTTPS
Port: 443
Path: /health
Interval: 30 seconds
Timeout: 30 seconds
Unhealthy Threshold: 3
```

The backend application should expose a health endpoint that accurately represents its readiness to serve requests.

```mermaid
flowchart TD
    Probe["Application Gateway Health Probe"]
    VM1["Backend 1"]
    VM2["Backend 2"]
    VM3["Backend 3"]
    Healthy["Healthy Backends"]
    Unhealthy["Unhealthy Backend"]

    Probe --> VM1
    Probe --> VM2
    Probe --> VM3

    VM1 --> Healthy
    VM2 --> Healthy
    VM3 --> Unhealthy
```

Unhealthy backends are excluded from normal request distribution until they become healthy again.

# 🗁 Routing Rules

A routing rule connects a listener to backend routing behavior.

Application Gateway supports:

* Basic routing rules.
* Path-based routing rules.

**Basic Routing Rule**

Forwards requests from a listener to a selected backend pool using associated backend HTTP settings.

**Path-Based Routing Rule**

Forwards requests to different backend pools according to URL path patterns.

Example:

```text
/app/*       -> pool-application
/api/*       -> pool-api
/images/*    -> pool-static
```

```mermaid
flowchart TD
    Client["HTTP Request"]
    Listener["Application Gateway Listener"]
    Rule["Path-Based Routing"]
    App["/app/*"]
    API["/api/*"]
    Images["/images/*"]
    PoolApp["Application Backend"]
    PoolAPI["API Backend"]
    PoolImages["Static Backend"]

    Client --> Listener
    Listener --> Rule
    Rule --> App
    Rule --> API
    Rule --> Images
    App --> PoolApp
    API --> PoolAPI
    Images --> PoolImages
```

# 🗁 URL Path-Based Routing

Path-based routing allows different application components to use separate backend pools.

Example:

| Request path | Backend |
|---|---|
| `/` | `pool-web` |
| `/api/*` | `pool-api` |
| `/admin/*` | `pool-admin` |
| `/media/*` | `pool-media` |

This architecture can separate application responsibilities without requiring separate public frontend IP addresses for every service.

Path-based routing is based on URL path matching, not arbitrary application business logic.

# 🗁 Host-Based Routing

Host-based routing uses the hostname in an HTTP request to select a listener and associated routing rule.

Example:

| Hostname | Backend pool |
|---|---|
| `www.example.com` | `pool-website` |
| `api.example.com` | `pool-api` |
| `admin.example.com` | `pool-admin` |

This is useful when hosting multiple applications under different domain names.

DNS records must resolve the relevant hostnames to the Application Gateway frontend IP address.

# 🗁 TLS Termination

TLS termination allows Application Gateway to decrypt incoming HTTPS connections.

The gateway can then forward traffic to backend servers using HTTP or HTTPS.

There are two common configurations:

**TLS Termination**

```text
Client -- HTTPS --> Application Gateway -- HTTP --> Backend
```

**End-to-End TLS**

```text
Client -- HTTPS --> Application Gateway -- HTTPS --> Backend
```

End-to-end TLS protects traffic between the gateway and backend servers as well as traffic between clients and the gateway.

Backend HTTPS configuration requires appropriate certificate and hostname validation settings.

```mermaid
flowchart LR
    Client["Client"]
    Gateway["Application Gateway<br/>TLS Termination"]
    Backend["Backend Server"]

    Client -->|"HTTPS"| Gateway
    Gateway -->|"HTTPS"| Backend
```

# 🗁 SSL and TLS Certificates

HTTPS listeners require a suitable TLS certificate.

Certificates can be configured using supported certificate sources and formats.

Common certificate management approaches include:

* Uploading a PFX certificate.
* Integrating with Azure Key Vault where supported.
* Managing certificate renewal and rotation.
* Configuring backend trust and hostname validation.

Example certificate workflow:

```mermaid
flowchart TD
    Certificate["TLS Certificate"]
    KeyVault["Azure Key Vault"]
    Gateway["Application Gateway"]
    Listener["HTTPS Listener"]
    Client["HTTPS Client"]

    Certificate --> KeyVault
    KeyVault --> Gateway
    Gateway --> Listener
    Client --> Listener
```

Certificate expiration and backend certificate validation should be monitored.

# 🗁 Web Application Firewall

Web Application Firewall (WAF) is a security capability that protects web applications against common HTTP-based attacks.

Application Gateway WAF can inspect incoming web requests using supported rule sets.

Common attack categories include:

* SQL injection.
* Cross-site scripting.
* Protocol violations.
* Malformed HTTP requests.
* Known malicious request patterns.

WAF supports two primary operating modes.

**Detection Mode**

Evaluates requests and records detected threats without blocking them.

**Prevention Mode**

Blocks requests that match configured blocking rules.

A recommended deployment process is to evaluate application traffic in Detection mode before enabling Prevention mode.

```mermaid
flowchart TD
    Request["Incoming HTTP Request"]
    WAF["Application Gateway WAF"]
    Rules["Managed and Custom Rules"]
    Allow["Forward Request"]
    Block["Block Request"]
    Log["Record Security Event"]

    Request --> WAF
    WAF --> Rules
    Rules -->|Allowed| Allow
    Rules -->|Blocked| Block
    Rules --> Log
```

WAF is not a substitute for secure application development, authentication, authorization, or input validation.

# 🗁 WAF Managed Rule Sets

WAF provides managed rule sets designed to detect common web vulnerabilities.

The available rule sets depend on the Application Gateway WAF configuration and current Azure support.

Managed rules can be supplemented with custom rules.

Custom rules can match conditions such as:

* Client IP addresses.
* Request headers.
* Request URI.
* Query strings.
* Request methods.
* Geographic match conditions where supported.

Use custom rules carefully to avoid blocking legitimate application traffic.

# 🗁 Rewrite Rules

Rewrite rules modify supported HTTP request and response headers.

They can be used to:

* Add security headers.
* Modify request headers.
* Remove sensitive response headers.
* Rewrite host-related information.
* Support application compatibility requirements.

Example security headers:

```text
Strict-Transport-Security
X-Content-Type-Options
X-Frame-Options
```

The exact rewrite configuration should reflect the application's security requirements.

# 🗁 Redirect Configuration

Application Gateway supports redirect configurations.

Common scenarios include:

* HTTP to HTTPS redirection.
* Redirecting one hostname to another.
* Redirecting requests to a different path.
* Redirecting requests to another listener.

Example:

```text
http://example.com
        |
        v
https://example.com
```

This ensures that clients use HTTPS for protected application communication.

# 🗁 Application Gateway Autoscaling

Application Gateway v2 supports autoscaling.

Autoscaling adjusts gateway capacity according to traffic demand within configured capacity limits.

Two common capacity settings are:

* Minimum capacity.
* Maximum capacity.

A minimum capacity can keep baseline resources available, while a maximum capacity limits scaling.

Autoscaling can help manage variable application traffic without requiring administrators to manually resize the gateway for every workload change.

# 🗁 Application Gateway Availability Zones

Application Gateway v2 supports availability-zone configurations in supported Azure regions.

A zone-redundant deployment can distribute gateway capacity across availability zones.

This improves resilience against the failure of a single availability zone.

Backend workloads should also be deployed across suitable availability zones to provide end-to-end application resilience.

# 🗁 Application Gateway v2

Application Gateway v2 is the modern deployment generation.

Important capabilities include:

* Autoscaling.
* Availability-zone support.
* Static frontend IP support.
* Improved performance.
* WAF v2 support.
* Private and public frontend configurations.
* Integration with Azure Key Vault for certificate management.

For new deployments, Application Gateway v2 is generally the appropriate choice.

# 🗁 Creating Application Gateway Using Azure Portal

To create an Application Gateway:

1. Sign in to the Azure Portal.
2. Search for **Application Gateways**.
3. Select **Create**.
4. Choose the subscription.
5. Select the resource group.
6. Enter the gateway name.
7. Select the region.
8. Choose the Standard_v2 or WAF_v2 SKU.
9. Configure the virtual network.
10. Select a dedicated Application Gateway subnet.
11. Configure the frontend IP.
12. Configure the listener.
13. Configure the backend pool.
14. Configure backend HTTP settings.
15. Configure a health probe.
16. Create a routing rule.
17. Review the configuration.
18. Deploy the gateway.

Example:

| Setting | Value |
|---|---|
| Name | `agw-web` |
| SKU | Standard_v2 |
| Tier | Standard_v2 |
| Resource Group | `rg-application-gateway` |
| Region | `East US` |
| VNet | `vnet-production` |
| Subnet | `snet-application-gateway` |

Application Gateway requires a dedicated subnet. Do not deploy unrelated resources into that subnet.

# 🗁 Creating Application Gateway Using Azure CLI

Azure CLI provides commands for deploying and managing Application Gateway.

**Step 1: Sign in**

```bash
az login
```

**Step 2: Create a resource group**

```bash
az group create \
  --name rg-agw-lab \
  --location eastus
```

**Step 3: Create a virtual network**

```bash
az network vnet create \
  --resource-group rg-agw-lab \
  --name vnet-agw \
  --location eastus \
  --address-prefixes 10.130.0.0/16 \
  --subnet-name snet-agw \
  --subnet-prefixes 10.130.0.0/24
```

**Step 4: Create a backend subnet**

```bash
az network vnet subnet create \
  --resource-group rg-agw-lab \
  --vnet-name vnet-agw \
  --name snet-backend \
  --address-prefixes 10.130.1.0/24
```

The Application Gateway subnet is dedicated to Application Gateway instances.

**Step 5: Create a public IP address**

```bash
az network public-ip create \
  --resource-group rg-agw-lab \
  --name pip-agw \
  --location eastus \
  --sku Standard \
  --allocation-method Static
```

# 🗁 Creating Application Gateway

Create a Standard_v2 Application Gateway:

```bash
az network application-gateway create \
  --resource-group rg-agw-lab \
  --name agw-web \
  --location eastus \
  --sku Standard_v2 \
  --capacity 2 \
  --vnet-name vnet-agw \
  --subnet snet-agw \
  --public-ip-address pip-agw \
  --frontend-port 80 \
  --http-settings-port 80 \
  --http-settings-protocol Http \
  --routing-rule-type Basic \
  --servers 10.130.1.4 10.130.1.5
```

This command creates a basic HTTP Application Gateway with two backend IP addresses.

The backend servers must exist and be reachable. Their application services must also respond correctly to the configured health checks.

# 🗁 Inspecting Application Gateway

Inspect the gateway:

```bash
az network application-gateway show \
  --resource-group rg-agw-lab \
  --name agw-web \
  --output json
```

List Application Gateways:

```bash
az network application-gateway list \
  --resource-group rg-agw-lab \
  --output table
```

List backend health:

```bash
az network application-gateway show-backend-health \
  --resource-group rg-agw-lab \
  --name agw-web \
  --output json
```

Backend health information helps identify connectivity and application availability problems.

# 🗁 Managing Backend Pools

List backend pools:

```bash
az network application-gateway address-pool list \
  --resource-group rg-agw-lab \
  --gateway-name agw-web \
  --output table
```

Inspect a backend pool:

```bash
az network application-gateway address-pool show \
  --resource-group rg-agw-lab \
  --gateway-name agw-web \
  --name appGatewayBackendPool \
  --output json
```

Backend pool names depend on the gateway configuration.

# 🗁 Configuring HTTPS Listeners

An HTTPS listener requires a frontend port, protocol, hostname configuration where applicable, and a suitable TLS certificate.

A typical configuration includes:

```text
Frontend Port: 443
Protocol: HTTPS
Hostname: app.example.com
Certificate: app-certificate
```

Create a certificate object from a PFX file:

```bash
az network application-gateway ssl-cert create \
  --resource-group rg-agw-lab \
  --gateway-name agw-web \
  --name app-certificate \
  --cert-file app.pfx \
  --cert-password "your-certificate-password"
```

Certificate files and passwords must be managed securely.

After creating the certificate object, configure an HTTPS listener referencing that certificate.

# 🗁 Application Gateway and Virtual Networks

Application Gateway is deployed into a virtual network subnet.

The gateway communicates with backend targets using the virtual network and supported network connectivity.

Important networking considerations include:

* Dedicated Application Gateway subnet.
* Appropriate subnet address capacity.
* Backend network reachability.
* NSG rules compatible with Application Gateway requirements.
* Correct route table configuration.
* DNS resolution for hostname-based backend targets.
* Required service and management connectivity.

Avoid restrictive network policies that block required Application Gateway platform traffic or backend communication.

# 🗁 Application Gateway vs Azure Load Balancer

| Feature | Application Gateway | Azure Load Balancer |
|---|---|---|
| OSI layer | Layer 7 | Layer 4 |
| Protocols | HTTP and HTTPS | TCP and UDP |
| Host-based routing | Yes | No |
| Path-based routing | Yes | No |
| TLS termination | Yes | No |
| Web Application Firewall | Supported | No |
| Backend health probes | Yes | Yes |
| Typical use | Web application delivery | Network-flow distribution |

Choose the service based on the protocol and routing requirements of the application.

# 🗁 Application Gateway vs Azure Front Door

Azure Application Gateway and Azure Front Door both support HTTP and HTTPS application delivery, but they operate at different architectural scopes.

| Feature | Application Gateway | Azure Front Door |
|---|---|---|
| Scope | Regional | Global edge |
| Primary role | Regional application delivery | Global application delivery |
| Path-based routing | Yes | Yes |
| Host-based routing | Yes | Yes |
| TLS termination | Yes | Yes |
| WAF | Supported | Supported |
| Private backend integration | Supports private network backends | Supported through applicable origin connectivity features |
| Typical use | Regional application ingress | Global web application entry point |

Application Gateway is commonly used for regional traffic management and private network integration.

Azure Front Door is commonly used for global application acceleration, routing, and edge security.

They can also be combined in multi-region architectures.

# 🗁 Troubleshooting Application Gateway

| Problem | Possible cause | Investigation |
|---|---|---|
| Website is inaccessible | Frontend or listener misconfiguration | Inspect frontend IP and listener |
| HTTPS connection fails | Certificate or TLS configuration issue | Review certificate and listener |
| Backend is unhealthy | Probe failure | Inspect backend health |
| HTTP 502 response | Backend connection or health issue | Check backend HTTP settings and connectivity |
| HTTP 504 response | Backend response timeout | Review timeout and application performance |
| Incorrect website is displayed | Hostname or routing rule mismatch | Inspect multi-site listeners |
| Wrong backend receives request | Path-based rule mismatch | Review path maps |
| Backend hostname resolution fails | DNS configuration issue | Verify backend name resolution |
| WAF blocks valid requests | Managed or custom rule match | Inspect WAF logs and exclusions |
| Application Gateway deployment fails | Subnet or configuration problem | Review deployment error details |

A practical troubleshooting workflow:

```mermaid
flowchart TD
    Start["Application Gateway Issue"]
    Frontend["Check Frontend IP"]
    Listener["Check Listener and TLS"]
    Rules["Review Routing Rules"]
    Backend["Verify Backend Pool"]
    Probe["Inspect Backend Health"]
    Network["Check NSGs and Routes"]
    App["Check Backend Application"]
    WAF["Review WAF Events"]
    Result["Retest Application"]

    Start --> Frontend
    Frontend --> Listener
    Listener --> Rules
    Rules --> Backend
    Backend --> Probe
    Probe --> Network
    Network --> App
    App --> WAF
    WAF --> Result
```

# 🗁 Best Practices

Recommended Application Gateway practices:

* Use Application Gateway v2 for new deployments.
* Use WAF_v2 for applications requiring web application firewall protection.
* Deploy the gateway in a dedicated subnet.
* Plan subnet address capacity before deployment.
* Configure health probes that reflect actual backend readiness.
* Use HTTPS for public-facing applications.
* Manage certificates securely and monitor expiration.
* Use Key Vault integration where appropriate.
* Enable WAF Detection mode during initial evaluation.
* Review WAF logs before enabling Prevention mode.
* Use host-based and path-based routing to simplify application delivery.
* Restrict backend access to approved network sources.
* Monitor backend health and gateway metrics.
* Deploy across availability zones where supported and appropriate.
* Use autoscaling for variable workloads.
* Document listeners, routing rules, backend pools, and certificates.
* Test certificate renewal and failure scenarios.
* Review Application Gateway subnet NSG and route requirements.

# 🗁 Practical Lab

**Objective:** Deploy a basic Application Gateway, configure backend targets, and inspect backend health.

**Step 1: Create a resource group**

```bash
az group create \
  --name rg-agw-practice \
  --location eastus
```

**Step 2: Create a virtual network**

```bash
az network vnet create \
  --resource-group rg-agw-practice \
  --name vnet-practice \
  --location eastus \
  --address-prefixes 10.140.0.0/16 \
  --subnet-name snet-agw \
  --subnet-prefixes 10.140.0.0/24
```

**Step 3: Create a backend subnet**

```bash
az network vnet subnet create \
  --resource-group rg-agw-practice \
  --vnet-name vnet-practice \
  --name snet-backend \
  --address-prefixes 10.140.1.0/24
```

**Step 4: Create a public IP**

```bash
az network public-ip create \
  --resource-group rg-agw-practice \
  --name pip-practice \
  --location eastus \
  --sku Standard \
  --allocation-method Static
```

**Step 5: Deploy Application Gateway**

```bash
az network application-gateway create \
  --resource-group rg-agw-practice \
  --name agw-practice \
  --location eastus \
  --sku Standard_v2 \
  --capacity 2 \
  --vnet-name vnet-practice \
  --subnet snet-agw \
  --public-ip-address pip-practice \
  --frontend-port 80 \
  --http-settings-port 80 \
  --http-settings-protocol Http \
  --routing-rule-type Basic \
  --servers 10.140.1.4 10.140.1.5
```

**Step 6: Inspect the gateway**

```bash
az network application-gateway show \
  --resource-group rg-agw-practice \
  --name agw-practice \
  --output json
```

**Step 7: Inspect backend health**

```bash
az network application-gateway show-backend-health \
  --resource-group rg-agw-practice \
  --name agw-practice \
  --output json
```

**Step 8: Inspect the public IP**

```bash
az network public-ip show \
  --resource-group rg-agw-practice \
  --name pip-practice \
  --query ipAddress \
  --output tsv
```

**Step 9: Clean up**

```bash
az group delete \
  --name rg-agw-practice \
  --yes \
  --no-wait
```

The example uses illustrative backend IP addresses. For a working application test, deploy backend servers at those addresses, configure their web services, and verify that Application Gateway health probes can reach them.

# 🗁 Knowledge Check

1. What is Azure Application Gateway?
2. Which OSI layer does Application Gateway operate at?
3. What is the difference between Application Gateway and Azure Load Balancer?
4. What is a frontend IP configuration?
5. What is a listener?
6. What is the difference between basic and multi-site listeners?
7. What is a backend pool?
8. What are backend HTTP settings?
9. What is the purpose of a health probe?
10. What is path-based routing?
11. What is host-based routing?
12. What is TLS termination?
13. What is end-to-end TLS?
14. What is the purpose of a WAF?
15. What is the difference between WAF Detection and Prevention modes?
16. What are rewrite rules?
17. What is Application Gateway autoscaling?
18. Why does Application Gateway require a dedicated subnet?
19. How can Application Gateway support multiple websites?
20. What is the difference between Application Gateway and Azure Front Door?
21. What can cause an HTTP 502 response?
22. How can you inspect backend health using Azure CLI?
23. Why should TLS certificates be monitored?
24. How can NSGs affect Application Gateway connectivity?

# 🗁 Official Documentation

* [Azure Application Gateway Overview](https://learn.microsoft.com/azure/application-gateway/overview)
* [Application Gateway Components](https://learn.microsoft.com/azure/application-gateway/application-gateway-components)
* [Application Gateway Configuration](https://learn.microsoft.com/azure/application-gateway/configuration-overview)
* [Application Gateway Listeners](https://learn.microsoft.com/azure/application-gateway/configuration-listeners)
* [Application Gateway Routing Rules](https://learn.microsoft.com/azure/application-gateway/configuration-request-routing-rules)
* [Application Gateway Path-Based Routing](https://learn.microsoft.com/azure/application-gateway/url-route-overview)
* [Application Gateway Health Probes](https://learn.microsoft.com/azure/application-gateway/application-gateway-probe-overview)
* [Application Gateway TLS Termination](https://learn.microsoft.com/azure/application-gateway/ssl-overview)
* [Application Gateway Web Application Firewall](https://learn.microsoft.com/azure/web-application-firewall/ag/ag-overview)
* [Application Gateway Autoscaling](https://learn.microsoft.com/azure/application-gateway/application-gateway-autoscaling-zone-redundant)
* [Application Gateway Troubleshooting](https://learn.microsoft.com/azure/application-gateway/application-gateway-troubleshooting-502)
* [Azure CLI Application Gateway Commands](https://learn.microsoft.com/cli/azure/network/application-gateway)
* [Azure Front Door Overview](https://learn.microsoft.com/azure/frontdoor/front-door-overview)
