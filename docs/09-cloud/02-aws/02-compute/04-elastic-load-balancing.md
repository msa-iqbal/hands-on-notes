# Elastic Load Balancing (ELB)

**Elastic Load Balancing (ELB)** is an AWS service that automatically distributes incoming application traffic across multiple targets, such as EC2 instances, containers, IP addresses, and Lambda functions.

It improves application availability, scalability, and fault tolerance by distributing requests across healthy resources instead of directing all traffic to a single server.

ELB continuously monitors target health and can route traffic only to healthy targets.

# 🗁 What Is Load Balancing?

Load balancing is the process of distributing incoming network or application requests across multiple backend resources.

Consider a web application running on three EC2 instances.

Without a load balancer, clients may need to connect directly to individual instances. This creates additional complexity when managing traffic, instance failures, and scaling.

With a load balancer, clients connect to a single endpoint. The load balancer distributes incoming requests across the registered instances.

```mermaid
flowchart TD
    A["Clients"] --> B["Load Balancer"]
    B --> C["EC2 Instance 1"]
    B --> D["EC2 Instance 2"]
    B --> E["EC2 Instance 3"]
```

This architecture provides several benefits:

* Distributes traffic across multiple resources.
* Improves application availability.
* Reduces the impact of individual instance failures.
* Supports horizontal scaling.
* Simplifies application access through a common endpoint.
* Enables health-based traffic routing.

# 🗁 What Is Elastic Load Balancing?

Elastic Load Balancing is AWS's managed load balancing service.

AWS manages the underlying load balancer infrastructure, allowing users to configure listeners, routing rules, target groups, and health checks without managing individual load balancer servers.

ELB automatically scales its load balancing capacity according to traffic demands.

Common use cases include:

* Web application traffic distribution.
* API request routing.
* Microservices communication.
* High-availability application architectures.
* TCP and UDP traffic distribution.
* Integration with EC2 Auto Scaling.

# 🗁 Types of AWS Load Balancers

AWS provides four primary types of Elastic Load Balancers.

* Application Load Balancer (ALB).
* Network Load Balancer (NLB).
* Gateway Load Balancer (GWLB).
* Classic Load Balancer (CLB).

Each type operates at different network layers and supports different traffic patterns.

# 🗁 Application Load Balancer (ALB)

An **Application Load Balancer** operates at Layer 7 of the OSI model, the application layer.

It is designed for HTTP and HTTPS traffic and supports advanced content-based routing.

ALB can route requests based on:

* URL paths.
* Hostnames.
* HTTP headers.
* HTTP methods.
* Query strings.
* Source IP addresses.

For example, a single ALB can route different application paths to different target groups.

```mermaid
flowchart TD
    A["Client Requests"] --> B["Application Load Balancer"]
    B --> C["/api/*"]
    B --> D["/admin/*"]
    B --> E["/images/*"]
    C --> F["API Target Group"]
    D --> G["Admin Target Group"]
    E --> H["Image Target Group"]
    F --> I["API Servers"]
    G --> J["Admin Servers"]
    H --> K["Image Servers"]
```

**ALB features**

* HTTP and HTTPS load balancing.
* Host-based routing.
* Path-based routing.
* HTTP header and query string routing.
* TLS termination.
* WebSocket support.
* Integration with AWS WAF.
* Integration with Amazon ECS and other application services.
* Integration with EC2 Auto Scaling.

**Example use cases**

* REST APIs.
* Web applications.
* Microservices.
* Container-based applications.
* Multi-tenant applications.

# 🗁 Network Load Balancer (NLB)

A **Network Load Balancer** operates at Layer 4 of the OSI model, the transport layer.

It is designed to handle TCP, UDP, and TLS traffic with high performance and low latency.

Unlike ALB, NLB does not make routing decisions based on HTTP paths or hostnames.

**NLB features**

* TCP and UDP load balancing.
* TLS listener support.
* Low-latency traffic handling.
* Static IP addresses.
* Elastic IP address support.
* High connection-handling capacity.
* Preservation of client source IP addresses in supported configurations.
* Integration with EC2 Auto Scaling.

**Example use cases**

* High-performance TCP applications.
* Real-time communication systems.
* Gaming infrastructure.
* IoT communication services.
* Applications requiring static IP addresses.
* Non-HTTP network services.

# 🗁 Gateway Load Balancer (GWLB)

A **Gateway Load Balancer** operates at Layer 3 of the OSI model, the network layer.

It is designed to deploy, scale, and manage virtual network appliances.

Examples include:

* Firewalls.
* Intrusion detection systems.
* Intrusion prevention systems.
* Deep packet inspection appliances.
* Network security appliances.

GWLB distributes traffic across registered virtual appliances and uses the GENEVE protocol for communication with those appliances.

```mermaid
flowchart TD
    A["Incoming Network Traffic"] --> B["Gateway Load Balancer"]
    B --> C["Security Appliance 1"]
    B --> D["Security Appliance 2"]
    B --> E["Security Appliance 3"]
    C --> F["Inspected Traffic"]
    D --> F
    E --> F
    F --> G["Application Network"]
```

**GWLB features**

* Transparent traffic inspection architecture.
* Integration with virtual appliances.
* Appliance health monitoring.
* Automatic scaling of the appliance fleet.
* GENEVE encapsulation.
* Centralized network security inspection.

**Example use cases**

* Centralized firewall infrastructure.
* Network traffic inspection.
* Security appliance deployment.
* Enterprise network protection.

# 🗁 Classic Load Balancer (CLB)

A **Classic Load Balancer** is the earlier generation of AWS load balancing.

It supports basic Layer 4 and Layer 7 load balancing capabilities.

Classic Load Balancer can distribute:

* TCP traffic.
* SSL/TLS traffic.
* HTTP traffic.
* HTTPS traffic.

It provides basic load balancing and health checking but does not offer the advanced routing capabilities of modern load balancers.

For new application architectures, Application Load Balancer or Network Load Balancer is generally preferred according to workload requirements.

# 🗁 Comparing AWS Load Balancer Types

| Feature | ALB | NLB | GWLB | CLB |
|---|---|---|---|---|
| OSI layer | Layer 7 | Layer 4 | Layer 3 | Layer 4 and 7 |
| Primary purpose | Application traffic | Network traffic | Appliance traffic | Basic load balancing |
| HTTP routing | Yes | No | No | Basic support |
| Path-based routing | Yes | No | No | No |
| Host-based routing | Yes | No | No | No |
| TCP support | Through HTTP-based application protocols | Yes | Network appliance traffic | Yes |
| UDP support | No | Yes | Through supported appliance architecture | No |
| Static IP | Not as a fixed per-AZ frontend in the same way as NLB | Yes | Yes, through its supported architecture | No |
| Typical use | Web applications and APIs | High-performance network services | Firewalls and inspection appliances | Legacy applications |

Choose a load balancer according to the traffic protocol, routing requirements, performance characteristics, and application architecture.

# 🗁 Core ELB Components

Elastic Load Balancing uses several important components.

**Load Balancer**

The load balancer receives incoming connections and distributes traffic to registered targets.

**Listener**

A listener checks for incoming connection requests using a configured protocol and port.

Examples:

* HTTP on port 80.
* HTTPS on port 443.
* TCP on port 8080.

A listener can use rules or a default action to determine how traffic should be handled.

**Listener Rules**

Listener rules define how requests are routed.

For an Application Load Balancer, rules can use conditions such as hostnames, paths, HTTP headers, and query strings.

**Target Group**

A target group contains the registered destinations that receive traffic.

Targets may include:

* EC2 instances.
* IP addresses.
* Lambda functions, for supported load balancer configurations.
* Application containers running on supported infrastructure.

A load balancer forwards requests to targets through its listener rules and associated target groups.

**Health Checks**

Health checks periodically test registered targets to determine whether they are healthy.

Unhealthy targets are generally removed from normal traffic routing until they become healthy again.

# 🗁 How Elastic Load Balancing Works

A typical application load balancing workflow is:

1. A client sends a request to the load balancer DNS endpoint.
2. The load balancer receives the connection through a listener.
3. Listener rules determine the appropriate routing action.
4. The load balancer selects a healthy target from the associated target group.
5. The target processes the request.
6. The response is returned to the client.

```mermaid
sequenceDiagram
    participant C as Client
    participant L as Load Balancer
    participant T as Target Group
    participant E as EC2 Instance

    C->>L: Send HTTP Request
    L->>T: Evaluate Routing Rules
    T->>E: Forward Request
    E->>T: Return Response
    T->>L: Forward Response
    L->>C: Return HTTP Response
```

The exact routing behavior depends on the load balancer type, listener configuration, target health, and routing rules.

# 🗁 Target Groups

A target group is a collection of destinations registered to receive traffic from a load balancer.

For example:

```text
Application Load Balancer
        |
        +-- Listener: HTTPS 443
                |
                +-- Target Group: Web
                        |
                        +-- EC2 Instance 1
                        +-- EC2 Instance 2
                        +-- EC2 Instance 3
```

Target groups define important configuration settings, including:

* Target type.
* Protocol.
* Port.
* Health check configuration.
* Registered targets.
* Target registration and deregistration behavior.

**Target types**

Application Load Balancers support several target types:

* `instance`: Routes traffic to EC2 instances using instance IDs.
* `ip`: Routes traffic to IP addresses.
* `lambda`: Routes requests to Lambda functions.

Network Load Balancers support instance, IP, and Application Load Balancer target types according to supported configurations.

Gateway Load Balancers use supported virtual appliance targets.

# 🗁 Health Checks

Health checks determine whether registered targets can receive traffic.

For an Application Load Balancer, health checks commonly use HTTP or HTTPS requests.

For a Network Load Balancer, health checks can use supported TCP, HTTP, or HTTPS configurations.

A health check can define:

* Protocol.
* Port.
* Health check path.
* Interval.
* Timeout.
* Healthy threshold.
* Unhealthy threshold.
* Expected response codes for supported HTTP checks.

Example:

```text
Protocol: HTTP
Port: 80
Path: /health
Interval: 30 seconds
Timeout: 5 seconds
Healthy Threshold: 3
Unhealthy Threshold: 3
```

A simple health check endpoint might return:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "status": "healthy"
}
```

The application should return a successful response only when it is ready to handle the relevant workload.

# 🗁 Cross-Zone Load Balancing

Cross-zone load balancing distributes incoming traffic across targets in multiple Availability Zones.

Without cross-zone load balancing, traffic distribution may be limited to targets within the same Availability Zone as the load balancer node, depending on the load balancer type and configuration.

With cross-zone load balancing, a load balancer node can distribute traffic across targets in enabled Availability Zones.

```mermaid
flowchart TD
    A["Incoming Traffic"] --> B["Load Balancer Node AZ-A"]
    A --> C["Load Balancer Node AZ-B"]
    B --> D["Targets AZ-A"]
    B --> E["Targets AZ-B"]
    C --> D
    C --> E
```

Cross-zone behavior and default settings differ among ALB, NLB, and GWLB.

It can improve traffic distribution when target counts differ between Availability Zones.

# 🗁 Connection Draining and Deregistration

When a target is removed from a target group, the load balancer must manage existing connections appropriately.

For Application Load Balancers and Classic Load Balancers, this behavior is commonly called connection draining or deregistration delay.

For Network Load Balancers, deregistration delay and connection termination settings govern related behavior.

The purpose is to avoid abruptly interrupting existing requests when targets are removed.

For example, during an Auto Scaling scale-in operation:

1. The instance is selected for termination.
2. The target is deregistered.
3. Existing requests are allowed time to complete according to the configured behavior.
4. The instance is terminated.

This is especially important for applications that handle long-running requests or persistent connections.

# 🗁 Integrating ELB With EC2 Auto Scaling

Elastic Load Balancing and EC2 Auto Scaling are commonly used together.

Auto Scaling controls the number of EC2 instances, while the load balancer distributes traffic across registered healthy targets.

```mermaid
flowchart TD
    A["Internet Users"] --> B["Application Load Balancer"]
    B --> C["Target Group"]
    C --> D["EC2 Instance 1"]
    C --> E["EC2 Instance 2"]
    C --> F["EC2 Instance 3"]

    G["EC2 Auto Scaling Group"] --> D
    G --> E
    G --> F

    H["CloudWatch Metrics"] --> G
    G --> I["Launch or Terminate Instances"]
```

When a new instance launches, Auto Scaling can register it with the associated target group.

When an instance is terminated, it can be deregistered from the target group.

This architecture provides:

* Automatic capacity adjustment.
* Health-based traffic distribution.
* Instance replacement.
* Horizontal scalability.
* Improved application availability.

# 🗁 Creating an Application Load Balancer

Creating an ALB generally involves these steps:

1. Create or identify a VPC.
2. Create public subnets in at least two Availability Zones for a typical internet-facing architecture.
3. Create a security group for the load balancer.
4. Create a target group.
5. Register EC2 instances or configure automatic registration through an Auto Scaling Group.
6. Create an Application Load Balancer.
7. Select internet-facing or internal scheme.
8. Configure listeners.
9. Configure listener rules.
10. Configure health checks.
11. Test traffic routing.

An internet-facing ALB requires suitable network configuration, including public subnets and appropriate routing to an Internet Gateway.

An internal ALB is designed to receive traffic from within a private network.

# 🗁 Creating a Target Group Using AWS CLI

Example:

```bash
aws elbv2 create-target-group \
  --name web-target-group \
  --protocol HTTP \
  --port 80 \
  --vpc-id vpc-0123456789abcdef0 \
  --target-type instance \
  --health-check-protocol HTTP \
  --health-check-path /health \
  --region us-east-1
```

This creates an HTTP target group for EC2 instances.

The VPC ID is a placeholder and must be replaced with a valid VPC ID.

# 🗁 Registering EC2 Instances

Register an EC2 instance with the target group:

```bash
aws elbv2 register-targets \
  --target-group-arn arn:aws:elasticloadbalancing:us-east-1:123456789012:targetgroup/web-target-group/abcdef1234567890 \
  --targets Id=i-0123456789abcdef0 \
  --region us-east-1
```

Multiple instances can be registered in the same target group.

# 🗁 Creating an Application Load Balancer Using AWS CLI

Example:

```bash
aws elbv2 create-load-balancer \
  --name web-application-lb \
  --type application \
  --scheme internet-facing \
  --subnets subnet-11111111 subnet-22222222 \
  --security-groups sg-0123456789abcdef0 \
  --region us-east-1
```

This creates an internet-facing Application Load Balancer.

For an internet-facing ALB, the selected subnets must meet the service's Availability Zone and network requirements.

# 🗁 Creating an ALB Listener

Create an HTTP listener:

```bash
aws elbv2 create-listener \
  --load-balancer-arn arn:aws:elasticloadbalancing:us-east-1:123456789012:loadbalancer/app/web-application-lb/abcdef1234567890 \
  --protocol HTTP \
  --port 80 \
  --default-actions Type=forward,TargetGroupArn=arn:aws:elasticloadbalancing:us-east-1:123456789012:targetgroup/web-target-group/abcdef1234567890 \
  --region us-east-1
```

The listener forwards incoming HTTP requests to the configured target group.

For production HTTPS traffic, configure an HTTPS listener with an appropriate TLS certificate, commonly managed through AWS Certificate Manager.

# 🗁 Viewing Load Balancers

List configured load balancers:

```bash
aws elbv2 describe-load-balancers \
  --region us-east-1
```

View target group health:

```bash
aws elbv2 describe-target-health \
  --target-group-arn arn:aws:elasticloadbalancing:us-east-1:123456789012:targetgroup/web-target-group/abcdef1234567890 \
  --region us-east-1
```

The target health response includes information about registered targets and their current health states.

# 🗁 TLS Termination

TLS termination is the process of decrypting encrypted HTTPS traffic at the load balancer before forwarding traffic to backend targets.

For example:

```mermaid
flowchart LR
    A["Client HTTPS Request"] --> B["ALB"]
    B --> C["TLS Termination"]
    C --> D["HTTP Request"]
    D --> E["EC2 Application"]
```

An Application Load Balancer can use certificates from AWS Certificate Manager.

Benefits include:

* Centralized certificate management.
* Reduced TLS processing requirements on backend instances.
* Simplified HTTPS configuration.
* Centralized security policy management.

For end-to-end encryption, the connection from the load balancer to backend targets can also use HTTPS.

# 🗁 Security Best Practices

* Use HTTPS listeners for public web applications.
* Manage certificates through AWS Certificate Manager.
* Restrict security group rules to required traffic.
* Allow backend instances to accept application traffic from the load balancer's security group.
* Use private subnets for backend instances where appropriate.
* Enable access logging when operationally required.
* Configure appropriate health check paths.
* Use AWS WAF with supported Application Load Balancer configurations.
* Avoid exposing backend instances directly to the internet unnecessarily.
* Use least-privilege IAM permissions for load balancer administration.
* Monitor access patterns and load balancer metrics.
* Configure TLS policies according to application security requirements.

# 🗁 Monitoring Elastic Load Balancing

Amazon CloudWatch provides metrics for monitoring load balancer performance and health.

Important Application Load Balancer metrics include:

* `RequestCount`: Number of requests processed.
* `TargetResponseTime`: Time taken for targets to respond.
* `HTTPCode_ELB_4XX_Count`: Number of HTTP 4XX responses generated by the load balancer.
* `HTTPCode_ELB_5XX_Count`: Number of HTTP 5XX responses generated by the load balancer.
* `HTTPCode_Target_4XX_Count`: Number of HTTP 4XX responses returned by targets.
* `HTTPCode_Target_5XX_Count`: Number of HTTP 5XX responses returned by targets.
* `HealthyHostCount`: Number of healthy registered targets.
* `UnHealthyHostCount`: Number of unhealthy registered targets.
* `ActiveConnectionCount`: Number of active connections.

Metric availability and dimensions depend on the load balancer type.

Monitoring helps identify:

* Increased request volume.
* Backend application errors.
* Unhealthy targets.
* High response latency.
* Connection problems.
* Uneven traffic distribution.

# 🗁 Common Load Balancer Problems

**Targets are unhealthy**

Possible causes:

* Application is not running.
* Health check path is incorrect.
* Health check port is incorrect.
* Security groups block traffic from the load balancer.
* Network ACLs prevent required communication.
* The application returns an unexpected HTTP status code.

Check the target health reason and verify connectivity from the load balancer to the target.

**Load balancer returns HTTP 502**

Possible causes:

* Backend application closes connections unexpectedly.
* Backend returns an invalid response.
* Target protocol or port is incorrect.
* The target is unavailable.
* The load balancer cannot establish a valid connection to the backend.

Review application logs, target health, and listener configuration.

**Load balancer returns HTTP 503**

Possible causes:

* No registered healthy targets are available.
* The target group is empty.
* All registered targets are unhealthy.
* A listener rule references an unavailable target group.

Verify target registration and health status.

**Load balancer returns HTTP 504**

Possible causes:

* Backend response exceeds the configured timeout.
* Application processing takes too long.
* Network connectivity problems exist between the load balancer and targets.
* Backend dependencies are slow or unavailable.

Review target response time, application performance, and connection behavior.

**Requests do not reach backend instances**

Possible causes:

* Incorrect listener configuration.
* Incorrect listener rules.
* Target group association is missing.
* Security group configuration is incorrect.
* Network routing is incomplete.

Inspect the listener, target group, and network configuration.

# 🗁 Practical Exercises

**Exercise: Create an Application Load Balancer**

1. Launch two EC2 instances in separate Availability Zones.
2. Install and configure Nginx on both instances.
3. Create a target group.
4. Register both EC2 instances.
5. Configure an HTTP health check.
6. Create an Application Load Balancer.
7. Configure an HTTP listener.
8. Test the load balancer DNS endpoint.
9. Verify that both instances receive requests.

**Exercise: Test Target Health**

1. Confirm that both targets are healthy.
2. Stop Nginx on one instance.
3. Wait for the health check to detect the failure.
4. Inspect target health.
5. Send additional requests.
6. Verify that traffic is routed to healthy targets.

**Exercise: Configure Path-Based Routing**

1. Create an API target group.
2. Create an administration target group.
3. Configure an ALB listener.
4. Add a rule for `/api/*`.
5. Add a rule for `/admin/*`.
6. Test both routes.

**Exercise: Integrate Auto Scaling**

1. Create an Auto Scaling Group.
2. Attach the target group.
3. Configure minimum and maximum capacity.
4. Launch additional instances.
5. Verify that new instances register automatically.
6. Test instance replacement.

**Exercise: Configure HTTPS**

1. Register or use a domain name.
2. Request a certificate through AWS Certificate Manager.
3. Validate domain ownership.
4. Create an HTTPS listener.
5. Associate the certificate.
6. Test secure application access.

# 🗁 Knowledge Check

* What is Elastic Load Balancing?
* Why is load balancing important for high availability?
* What are the four types of AWS load balancers?
* What is the difference between ALB and NLB?
* Which load balancer is designed for virtual network appliances?
* What is the primary purpose of a Classic Load Balancer?
* What is a listener?
* What is a target group?
* What is the purpose of a health check?
* What is cross-zone load balancing?
* What is connection draining or deregistration delay?
* How does ELB integrate with EC2 Auto Scaling?
* What is TLS termination?
* What causes HTTP 502, 503, and 504 errors?
* Which CloudWatch metrics help monitor an Application Load Balancer?

# 🗁 Summary

Elastic Load Balancing distributes incoming traffic across multiple backend targets to improve application availability, scalability, and reliability.

Important concepts include:

* Application Load Balancer.
* Network Load Balancer.
* Gateway Load Balancer.
* Classic Load Balancer.
* Listeners and listener rules.
* Target groups.
* Health checks.
* Cross-zone load balancing.
* Connection draining and deregistration.
* TLS termination.
* EC2 Auto Scaling integration.
* CloudWatch monitoring.
* Load balancer security and troubleshooting.

Elastic Load Balancing is a fundamental service for building scalable, highly available AWS applications.
