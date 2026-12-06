# Scalable Compute

Scalable compute is the ability of a computing system to increase or decrease its processing capacity according to workload requirements.

Cloud platforms provide scalable compute resources that allow applications to handle changing traffic, processing demands, and business workloads without requiring permanent infrastructure sized for peak demand.

Scalability is a fundamental cloud architecture principle. It supports application performance, resource efficiency, cost optimization, high availability, and business growth.

A scalable architecture should accommodate increasing workloads while maintaining acceptable response times, throughput, reliability, and operational costs.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Explain scalable compute and its importance.
* Understand vertical and horizontal scaling.
* Differentiate scaling from elasticity.
* Understand workload characteristics and scaling metrics.
* Design scalable application architectures.
* Understand load balancing and distributed processing.
* Explore cloud-native scaling technologies.
* Understand database and storage scaling considerations.
* Identify common scalability bottlenecks.
* Implement and test a scalable application.

# 🗁 What Is Scalable Compute?

Scalable compute refers to the ability of a computing environment to accommodate changing workloads by adjusting available processing resources.

For example, an application may normally receive 1,000 requests per minute but experience 20,000 requests per minute during a promotional event.

A scalable architecture can increase available compute capacity to handle the additional demand.

```mermaid
flowchart TD
    A["Incoming Workload"] --> B["Scaling Controller"]
    B --> C{"Capacity Required?"}
    C -->|Increase| D["Add Compute Resources"]
    C -->|Decrease| E["Remove Excess Resources"]
    D --> F["Load Balancer"]
    E --> F
    F --> G["Application Instances"]
    G --> H["Shared Data Services"]
```

The objective is to maintain sufficient capacity without continuously operating unnecessary resources.

# 🗁 Why Scalability Matters

Applications experience changing workloads for many reasons:

* Increasing user numbers.
* Seasonal traffic.
* Marketing campaigns.
* Product launches.
* Data processing workloads.
* Background job queues.
* Geographic expansion.
* Business growth.
* Unexpected traffic spikes.

Without scalability, applications may experience:

* High response times.
* CPU and memory exhaustion.
* Request failures.
* Database overload.
* Service interruptions.
* Increased operational costs.

Scalable compute helps applications accommodate workload growth while maintaining predictable performance.

# 🗁 Types of Scaling

There are two primary compute scaling approaches.

**Vertical Scaling**

Vertical scaling increases or decreases the resources assigned to an individual compute instance.

Examples:

* Increasing CPU cores.
* Increasing memory.
* Upgrading storage performance.
* Increasing network capacity.

```mermaid
flowchart TD
    A["Small Compute Instance"] --> B["Increase Resources"]
    B --> C["Larger Compute Instance"]
```

**Horizontal Scaling**

Horizontal scaling increases or decreases the number of compute instances.

Examples:

* Adding virtual machines.
* Increasing container replicas.
* Increasing application workers.
* Adding database replicas.

```mermaid
flowchart TD
    A["Application Instance 1"] --> B["Load Balancer"]
    C["Application Instance 2"] --> B
    D["Application Instance 3"] --> B
    E["Application Instance 4"] --> B
```

# 🗁 Vertical vs Horizontal Scaling

| Feature | Vertical Scaling | Horizontal Scaling |
|---|---|---|
| Scaling Method | Increase instance resources | Add more instances |
| Architecture | Often simpler | Requires distributed design |
| Capacity Limit | Hardware or instance limits | Depends on architecture and quotas |
| Application Changes | Sometimes minimal | May require application changes |
| Failure Isolation | Limited | Can distribute failures |
| Load Balancing | Not always required | Commonly required |
| State Management | Often local | Shared or distributed state preferred |
| Cost Model | Larger instance pricing | Multiple instance pricing |
| Typical Use | Databases, specialized workloads | APIs, web services, workers |

Many production systems combine both approaches.

For example, an application may use larger instances and additional replicas to accommodate growth.

# 🗁 Scaling vs Elasticity

Scalability and elasticity are related but different concepts.

**Scalability** describes the ability of a system to accommodate increasing or decreasing workloads.

**Elasticity** describes the ability to dynamically adjust resources in response to changing demand.

| Concept | Meaning | Example |
|---|---|---|
| Scalability | Ability to handle workload growth | Supporting 100,000 concurrent users |
| Elasticity | Dynamically adjusting capacity | Adding instances during traffic spikes and removing them afterward |
| Auto Scaling | Automated resource adjustment | Increasing replicas when CPU utilization rises |
| Capacity Planning | Estimating required resources | Forecasting infrastructure needs for the next quarter |

A system can be scalable without being elastic.

For example, manually adding virtual machines increases capacity, but it does not provide automatic resource adjustment.

# 🗁 Scaling Dimensions

Compute capacity is only one part of application scalability.

A complete scalable architecture considers several dimensions.

**Compute Scalability**

The ability to increase processing resources.

Metrics include:

* CPU utilization.
* Memory utilization.
* Request throughput.
* Processing latency.
* Concurrent requests.

**Storage Scalability**

The ability to accommodate increasing data volumes and storage workloads.

Metrics include:

* Storage capacity.
* Read and write throughput.
* IOPS.
* Storage latency.
* Data growth rate.

**Network Scalability**

The ability to support increasing network traffic.

Metrics include:

* Bandwidth.
* Packet rate.
* Connection count.
* Network latency.
* Egress throughput.

**Database Scalability**

The ability to support increasing database operations and data volume.

Metrics include:

* Query throughput.
* Connection count.
* Query latency.
* Lock contention.
* Replication lag.

**Application Scalability**

The ability of application logic to process additional work.

Metrics include:

* Requests per second.
* Queue depth.
* Worker utilization.
* Error rate.
* Response time.

# 🗁 Scalability Metrics

Monitoring metrics helps determine when additional resources are required.

| Metric | Description | Common Scaling Signal |
|---|---|---|
| CPU Utilization | Processor usage | Sustained high utilization |
| Memory Utilization | Memory consumption | Increasing memory pressure |
| Request Count | Incoming request volume | Rising traffic |
| Response Time | Time required to respond | Increasing latency |
| Queue Depth | Pending messages or jobs | Growing backlog |
| Active Connections | Current connections | Connection saturation |
| Network Throughput | Data transferred per second | Network capacity pressure |
| Disk IOPS | Storage operations per second | Storage bottleneck |
| Database Connections | Active database connections | Connection limit approaching |

A single metric rarely provides a complete picture.

For example, high CPU utilization may indicate insufficient compute capacity, but it may also result from inefficient application code.

Scaling decisions should consider multiple metrics and application behavior.

# 🗁 Load Balancing and Scalability

Load balancing distributes incoming requests across multiple application instances.

It prevents individual instances from receiving an excessive portion of the workload.

```mermaid
flowchart TD
    A["Users"] --> B["Load Balancer"]
    B --> C["Application Instance 1"]
    B --> D["Application Instance 2"]
    B --> E["Application Instance 3"]
    B --> F["Application Instance 4"]
    C --> G["Shared Database"]
    D --> G
    E --> G
    F --> G
```

Common load balancing algorithms include:

* Round Robin.
* Weighted Round Robin.
* Least Connections.
* Weighted Least Connections.
* IP Hash.
* Least Response Time.

The algorithm should match the application's request patterns and backend characteristics.

Load balancing alone does not increase capacity. It distributes workloads across available resources.

# 🗁 Stateless Architecture and Scalability

Stateless applications are generally easier to scale horizontally because requests do not depend on local session state maintained by a particular instance.

A stateless architecture typically stores persistent data in external systems.

```mermaid
flowchart TD
    A["Client"] --> B["Load Balancer"]
    B --> C["Application Instance 1"]
    B --> D["Application Instance 2"]
    B --> E["Application Instance 3"]
    C --> F["Shared Database"]
    D --> F
    E --> F
    C --> G["Distributed Cache"]
    D --> G
    E --> G
```

Benefits include:

* Easier instance replacement.
* Flexible load distribution.
* Simplified horizontal scaling.
* Reduced dependency on instance affinity.
* Better support for container orchestration.

Stateless application instances do not eliminate stateful dependencies.

Databases, caches, message brokers, and storage services must still be designed to handle increasing workloads.

# 🗁 Auto Scaling

Auto scaling automatically adjusts compute capacity according to configured policies.

A typical auto scaling system uses:

* Minimum capacity.
* Desired capacity.
* Maximum capacity.
* Scaling metrics.
* Scaling policies.
* Health checks.
* Cooldown or stabilization periods.

Example:

```mermaid
flowchart TD
    A["Monitor Application Metrics"] --> B{"Scaling Threshold Reached?"}
    B -->|No| A
    B -->|Yes| C{"Scale Out or Scale In?"}
    C -->|Scale Out| D["Add Instances"]
    C -->|Scale In| E["Remove Instances"]
    D --> F["Update Load Balancer"]
    E --> F
    F --> A
```

Scaling policies may use:

* Target tracking.
* Step scaling.
* Scheduled scaling.
* Predictive scaling.
* Queue-based scaling.
* Custom application metrics.

# 🗁 Horizontal Scaling Patterns

Different application workloads require different horizontal scaling strategies.

**Web Application Scaling**

Multiple application instances process incoming HTTP requests.

```mermaid
flowchart TD
    A["Browser"] --> B["Load Balancer"]
    B --> C["Web Server 1"]
    B --> D["Web Server 2"]
    B --> E["Web Server 3"]
    C --> F["Shared Database"]
    D --> F
    E --> F
```

**Background Worker Scaling**

Multiple workers process asynchronous jobs from a shared queue.

```mermaid
flowchart TD
    A["Application"] --> B["Message Queue"]
    B --> C["Worker 1"]
    B --> D["Worker 2"]
    B --> E["Worker 3"]
    C --> F["Result Store"]
    D --> F
    E --> F
```

**Microservices Scaling**

Each service scales independently according to its workload.

```mermaid
flowchart TD
    A["API Gateway"] --> B["User Service"]
    A --> C["Order Service"]
    A --> D["Payment Service"]
    B --> E["User Database"]
    C --> F["Order Database"]
    D --> G["Payment Database"]
```

**Container Scaling**

Container orchestration systems increase or decrease the number of running application replicas.

```mermaid
flowchart TD
    A["Kubernetes Cluster"] --> B["Deployment"]
    B --> C["Pod 1"]
    B --> D["Pod 2"]
    B --> E["Pod 3"]
    B --> F["Pod 4"]
```

# 🗁 Database Scalability

Database capacity often becomes a bottleneck when application traffic increases.

Common database scaling techniques include:

**Vertical Database Scaling**

Increase database CPU, memory, storage performance, or instance size.

**Read Replicas**

Distribute read operations across additional database instances.

**Database Sharding**

Divide data across multiple database nodes.

**Connection Pooling**

Reuse database connections instead of opening a new connection for every request.

**Caching**

Reduce repeated database queries by storing frequently accessed data.

**Query Optimization**

Improve query execution using indexes, query restructuring, and execution-plan analysis.

Example:

```mermaid
flowchart TD
    A["Application"] --> B["Database Router"]
    B --> C["Primary Database"]
    B --> D["Read Replica 1"]
    B --> E["Read Replica 2"]
    C --> F["Persistent Storage"]
```

Database scaling requires attention to transaction consistency, replication lag, connection limits, and write throughput.

# 🗁 Caching and Scalability

Caching reduces repeated computation and database access.

Common caching layers include:

* Browser cache.
* CDN cache.
* Reverse proxy cache.
* Application cache.
* Distributed cache.
* Database buffer cache.

Example:

```mermaid
flowchart TD
    A["Client Request"] --> B["Application"]
    B --> C["Distributed Cache"]
    C --> D{"Cache Hit?"}
    D -->|Yes| E["Return Cached Result"]
    D -->|No| F["Query Database"]
    F --> G["Update Cache"]
    G --> E
```

Caching can improve throughput and reduce latency, but it introduces additional concerns:

* Cache invalidation.
* Expiration.
* Stale data.
* Cache stampedes.
* Memory limits.
* Replication consistency.

# 🗁 Microservices and Independent Scaling

Microservices allow individual application components to scale independently.

For example, an e-commerce application may have separate services for:

* Authentication.
* Product catalog.
* Shopping cart.
* Orders.
* Payments.
* Notifications.

The product catalog may receive far more requests than the notification service.

Independent scaling allows infrastructure resources to be allocated according to each service's workload.

```mermaid
flowchart TD
    A["API Gateway"] --> B["Product Service"]
    A --> C["Order Service"]
    A --> D["Payment Service"]
    A --> E["Notification Service"]
    B --> F["Product Database"]
    C --> G["Order Database"]
    D --> H["Payment Database"]
    E --> I["Message Queue"]
```

Microservices introduce network communication, distributed transactions, service discovery, observability, and operational complexity.

They should be adopted when the benefits of independent deployment and scaling justify that complexity.

# 🗁 Queue-Based Scaling

Queue-based scaling increases processing capacity according to the number of pending jobs.

For example, an image-processing system may receive thousands of uploaded files.

Workers retrieve jobs from a message queue and process them independently.

```mermaid
flowchart TD
    A["Upload Service"] --> B["Job Queue"]
    B --> C["Worker 1"]
    B --> D["Worker 2"]
    B --> E["Worker 3"]
    B --> F["Worker 4"]
    C --> G["Object Storage"]
    D --> G
    E --> G
    F --> G
```

Useful scaling metrics include:

* Queue depth.
* Oldest message age.
* Message processing time.
* Worker utilization.
* Failed message count.

Queue-based scaling can be more effective than CPU-based scaling for workloads that process asynchronous tasks.

# 🗁 Container Scaling

Containers provide a portable deployment unit for scalable applications.

A container platform can run multiple replicas of the same application.

Kubernetes provides several scaling mechanisms.

**Manual Replica Scaling**

```bash
kubectl scale deployment web --replicas=5
```

**Horizontal Pod Autoscaler**

```bash
kubectl autoscale deployment web \
  --cpu-percent=70 \
  --min=2 \
  --max=10
```

**Inspect Scaling Resources**

```bash
kubectl get deployments
kubectl get pods
kubectl get hpa
```

The Horizontal Pod Autoscaler adjusts replica counts according to configured metrics.

Resource requests, resource limits, metrics availability, and application readiness affect scaling behavior.

# 🗁 Kubernetes Cluster Autoscaling

The Kubernetes Horizontal Pod Autoscaler adjusts workload replicas.

The Cluster Autoscaler adjusts cluster node capacity when configured and supported by the infrastructure provider.

These are different scaling layers.

```mermaid
flowchart TD
    A["Application Load"] --> B["Horizontal Pod Autoscaler"]
    B --> C["Increase Pod Replicas"]
    C --> D{"Enough Node Capacity?"}
    D -->|Yes| E["Schedule Pods"]
    D -->|No| F["Cluster Autoscaler"]
    F --> G["Add Nodes"]
    G --> E
```

A cluster may need more nodes when existing nodes cannot accommodate newly created Pods.

# 🗁 Cloud Compute Scalability

Major cloud platforms provide services for scalable compute.

**AWS**

* Amazon EC2 Auto Scaling.
* Elastic Load Balancing.
* Amazon ECS.
* Amazon EKS.
* AWS Lambda.
* AWS Fargate.

**Microsoft Azure**

* Virtual Machine Scale Sets.
* Azure App Service scaling.
* Azure Container Apps.
* Azure Kubernetes Service.
* Azure Functions.
* Azure Container Instances.

**Google Cloud**

* Compute Engine Managed Instance Groups.
* Google Kubernetes Engine.
* Cloud Run.
* Cloud Run functions.
* App Engine.
* Batch.

The appropriate service depends on workload characteristics, operational requirements, scaling behavior, and platform constraints.

# 🗁 AWS Scalable Compute Architecture

AWS provides scalable compute using virtual machines, containers, and serverless services.

Example architecture:

```mermaid
flowchart TD
    A["Users"] --> B["Application Load Balancer"]
    B --> C["EC2 Auto Scaling Group"]
    C --> D["Application Instance 1"]
    C --> E["Application Instance 2"]
    C --> F["Application Instance 3"]
    D --> G["Amazon RDS"]
    E --> G
    F --> G
    D --> H["Amazon ElastiCache"]
    E --> H
    F --> H
```

EC2 Auto Scaling manages the number of application instances.

Elastic Load Balancing distributes requests across healthy targets.

RDS and ElastiCache provide external data services.

# 🗁 Azure Scalable Compute Architecture

Azure supports scalable application architectures using App Service, Virtual Machine Scale Sets, containers, and managed databases.

Example:

```mermaid
flowchart TD
    A["Users"] --> B["Azure Application Gateway"]
    B --> C["Virtual Machine Scale Set"]
    C --> D["Application VM 1"]
    C --> E["Application VM 2"]
    C --> F["Application VM 3"]
    D --> G["Azure SQL Database"]
    E --> G
    F --> G
    D --> H["Azure Managed Redis"]
```

Azure scaling options vary by compute service and deployment configuration.

# 🗁 Google Cloud Scalable Compute Architecture

Google Cloud supports scalable applications through Managed Instance Groups, GKE, and Cloud Run.

Example:

```mermaid
flowchart TD
    A["Users"] --> B["Cloud Load Balancing"]
    B --> C["Managed Instance Group"]
    C --> D["Compute Engine VM 1"]
    C --> E["Compute Engine VM 2"]
    C --> F["Compute Engine VM 3"]
    D --> G["Cloud SQL"]
    E --> G
    F --> G
    D --> H["Memorystore"]
```

Managed Instance Groups can automatically add or remove instances based on configured autoscaling policies.

# 🗁 Scalability Bottlenecks

A bottleneck is a resource or component that limits the overall performance of a system.

Adding more application instances does not necessarily solve every performance problem.

For example, increasing API instances from 5 to 50 may overload a database that supports only a limited number of concurrent connections.

| Bottleneck | Symptoms | Potential Solution |
|---|---|---|
| CPU | High utilization, slow processing | Optimize code or add compute |
| Memory | Out-of-memory errors | Reduce memory usage or increase capacity |
| Database | Slow queries, connection exhaustion | Optimize queries and scale database |
| Network | High latency or saturation | Increase network capacity |
| Storage | High disk latency | Improve storage performance |
| Cache | High miss rate | Improve cache design |
| Queue | Growing backlog | Increase workers or processing efficiency |
| External API | Slow dependency responses | Use timeouts, caching, and circuit breakers |
| Lock Contention | Transactions wait for locks | Reduce contention and optimize transactions |

Scalability analysis should identify the limiting component before increasing infrastructure capacity.

# 🗁 Capacity Planning

Capacity planning estimates the resources required to support expected workloads.

It considers:

* Current resource utilization.
* Traffic growth.
* Seasonal demand.
* User growth.
* Request complexity.
* Data growth.
* Performance targets.
* Infrastructure limits.
* Budget constraints.

Example capacity estimate:

Suppose one application instance can safely handle 200 requests per second.

Expected workload:

```text
Expected traffic: 1,000 requests/second
Safe instance capacity: 200 requests/second
```

Required instance count:

\[
N = \frac{1000}{200} = 5
\]

Five instances provide the estimated raw capacity.

However, production systems should account for redundancy, traffic distribution, resource headroom, and failure scenarios.

If the architecture must maintain capacity after one instance fails, additional capacity is required.

# 🗁 Performance Testing and Load Testing

Performance testing measures application behavior under different workload conditions.

Common testing types include:

**Load Testing**

Tests expected workload levels.

**Stress Testing**

Tests behavior beyond expected capacity.

**Spike Testing**

Tests sudden workload increases.

**Endurance Testing**

Tests sustained workloads over extended periods.

**Scalability Testing**

Measures how system performance changes as resources increase.

Common tools include:

* Apache JMeter.
* k6.
* Locust.
* Gatling.
* wrk.

Example k6 script:

```javascript
import http from "k6/http";
import { check, sleep } from "k6";

export const options = {
    vus: 50,
    duration: "2m"
};

export default function () {
    const response = http.get(
        "http://localhost:3000/health"
    );

    check(response, {
        "status is 200": (r) => r.status === 200
    });

    sleep(1);
}
```

Run the test:

```bash
k6 run load-test.js
```

Monitor CPU, memory, response time, error rate, and database utilization during the test.

# 🗁 Scalability and Cost Optimization

Scalable infrastructure should balance performance with cost.

Excessive compute capacity increases spending, while insufficient capacity degrades application performance.

Useful cost optimization strategies include:

* Automatic scaling.
* Appropriate instance sizing.
* Scheduled scaling.
* Serverless execution for suitable workloads.
* Container resource optimization.
* Reserved capacity or committed-use discounts where appropriate.
* Spot capacity for interruption-tolerant workloads.
* Removing unused resources.
* Monitoring data transfer costs.
* Optimizing database queries and storage.

Cost optimization should not compromise required availability, durability, security, or performance.

# 🗁 Common Scalability Mistakes

**Scaling Only the Application Layer**

The database or another dependency may become the next bottleneck.

**Using CPU as the Only Scaling Metric**

Queue depth, latency, memory, and request count may provide better signals.

**Ignoring Application State**

Local session state can prevent flexible horizontal scaling.

**Adding Too Many Instances**

More instances can increase database connections and downstream load.

**Ignoring Startup Time**

New instances may take too long to become ready.

**Scaling Without Load Testing**

Unverified assumptions can lead to poor capacity decisions.

**Ignoring Scale-In Behavior**

Removing instances without graceful shutdown can interrupt requests or jobs.

**Overlooking Quotas**

Cloud provider quotas can prevent scaling beyond configured limits.

# 🗁 Scalability Best Practices

* Design applications for horizontal scaling where appropriate.
* Use load balancing across healthy instances.
* Separate compute from persistent data storage.
* Prefer stateless application processing.
* Use auto scaling with suitable metrics.
* Monitor end-to-end application performance.
* Identify bottlenecks before adding capacity.
* Optimize database queries and connection usage.
* Use caching for frequently accessed data.
* Use asynchronous processing for suitable workloads.
* Implement graceful startup and shutdown.
* Define minimum and maximum capacity.
* Maintain sufficient failure headroom.
* Test scaling behavior under realistic traffic.
* Account for cloud quotas and service limits.
* Monitor infrastructure costs.
* Use infrastructure as code.
* Validate failover and recovery behavior.

# 🗁 Practical Lab: Build and Scale an Express Application

This lab creates a simple Express application and runs multiple instances behind an Nginx load balancer.

You will observe how requests are distributed and how additional application instances increase processing capacity.

**Step 1: Create the Project**

```bash
mkdir scalable-compute-lab
cd scalable-compute-lab
npm init -y
```

Install Express:

```bash
npm install express
```

**Step 2: Create the Application**

Create `server.js`:

```javascript
const express = require("express");

const app = express();

const port = process.env.PORT || 3000;
const instance = process.env.INSTANCE_NAME || "instance-1";

app.get("/", (req, res) => {
    res.json({
        message: "Scalable Express Application",
        instance,
        timestamp: new Date().toISOString()
    });
});

app.get("/health", (req, res) => {
    res.status(200).json({
        status: "healthy",
        instance
    });
});

app.listen(port, "0.0.0.0", () => {
    console.log(`${instance} listening on port ${port}`);
});
```

**Step 3: Start Multiple Instances**

Start the first instance:

```bash
PORT=3001 INSTANCE_NAME=instance-1 node server.js
```

Start the second instance in another terminal:

```bash
PORT=3002 INSTANCE_NAME=instance-2 node server.js
```

Start the third instance:

```bash
PORT=3003 INSTANCE_NAME=instance-3 node server.js
```

**Step 4: Install Nginx**

On Debian or Ubuntu:

```bash
sudo apt update
sudo apt install nginx
```

**Step 5: Configure Load Balancing**

Create an Nginx configuration file:

```bash
sudo nano /etc/nginx/conf.d/scalable-app.conf
```

Add:

```nginx
upstream scalable_backend {
    server 127.0.0.1:3001;
    server 127.0.0.1:3002;
    server 127.0.0.1:3003;
}

server {
    listen 8080;

    location / {
        proxy_pass http://scalable_backend;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

**Step 6: Validate Nginx Configuration**

```bash
sudo nginx -t
```

Reload Nginx:

```bash
sudo systemctl reload nginx
```

**Step 7: Send Requests**

```bash
curl http://localhost:8080/
```

Send multiple requests:

```bash
for i in {1..10}; do
    curl -s http://localhost:8080/
    echo
done
```

Observe the instance name returned by each request.

Nginx distributes requests across the configured upstream servers using its default upstream behavior.

**Step 8: Simulate Instance Failure**

Stop one Express process.

Send requests again:

```bash
for i in {1..10}; do
    curl -s http://localhost:8080/
    echo
done
```

Nginx's basic upstream configuration does not provide comprehensive active application health checking. Production configurations should use appropriate health monitoring and failure-handling mechanisms.

**Step 9: Increase Capacity**

Start another application instance:

```bash
PORT=3004 INSTANCE_NAME=instance-4 node server.js
```

Add the new backend to the Nginx upstream:

```nginx
upstream scalable_backend {
    server 127.0.0.1:3001;
    server 127.0.0.1:3002;
    server 127.0.0.1:3003;
    server 127.0.0.1:3004;
}
```

Validate and reload:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

**Step 10: Perform Load Testing**

Install k6 using the official installation instructions.

Create `load-test.js`:

```javascript
import http from "k6/http";
import { check, sleep } from "k6";

export const options = {
    vus: 30,
    duration: "1m"
};

export default function () {
    const response = http.get(
        "http://localhost:8080/"
    );

    check(response, {
        "HTTP 200": (r) => r.status === 200
    });

    sleep(0.5);
}
```

Run:

```bash
k6 run load-test.js
```

Observe request throughput, response time, and error rate.

**Step 11: Compare Capacity**

Run tests with different numbers of application instances.

Record:

* Number of instances.
* Requests per second.
* Average response time.
* Error rate.
* CPU utilization.
* Memory utilization.

Compare the results to understand how additional compute resources affect the application.

**Lab Outcome**

You have built a horizontally scalable Express application using multiple instances and Nginx load balancing. You have also tested instance failure, added capacity, and measured application behavior under load.

# 🗁 Knowledge Check

1. What is scalable compute?
2. Why is scalability important in cloud computing?
3. What is the difference between vertical and horizontal scaling?
4. What is the difference between scalability and elasticity?
5. What are the main dimensions of scalability?
6. Which metrics can indicate insufficient compute capacity?
7. Why is load balancing important for horizontal scaling?
8. How does stateless architecture simplify scaling?
9. What is auto scaling?
10. What are minimum, desired, and maximum capacity?
11. How does queue-based scaling work?
12. What is the purpose of Kubernetes Horizontal Pod Autoscaler?
13. What is the difference between HPA and Cluster Autoscaler?
14. How can read replicas improve database scalability?
15. What is database sharding?
16. How does caching improve scalability?
17. Why can database connection limits become a bottleneck?
18. What is capacity planning?
19. What is the difference between load testing and stress testing?
20. What is spike testing?
21. Why should application startup time be considered during scaling?
22. How can excessive scaling increase costs?
23. Why should scale-in behavior be handled carefully?
24. How do cloud platforms support scalable compute?
25. How would you design a scalable application capable of handling sudden traffic spikes?

# 🗁 Official Documentation

* [AWS EC2 Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html)
* [AWS Elastic Load Balancing](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/what-is-load-balancing.html)
* [AWS ECS Service Auto Scaling](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-auto-scaling.html)
* [Azure Virtual Machine Scale Sets](https://learn.microsoft.com/azure/virtual-machine-scale-sets/overview)
* [Azure App Service Autoscale](https://learn.microsoft.com/azure/azure-monitor/autoscale/autoscale-get-started)
* [Google Compute Engine Autoscaling](https://cloud.google.com/compute/docs/autoscaler)
* [Google Cloud Run Autoscaling](https://cloud.google.com/run/docs/about-instance-autoscaling)
* [Kubernetes Horizontal Pod Autoscaling](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/)
* [Kubernetes Cluster Autoscaling Concepts](https://kubernetes.io/docs/concepts/cluster-administration/cluster-autoscaling/)
* [Nginx Load Balancing](https://nginx.org/en/docs/http/load_balancing.html)
* [k6 Documentation](https://grafana.com/docs/k6/latest/)
* [Google Cloud Architecture Framework](https://cloud.google.com/architecture/framework)
* [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
