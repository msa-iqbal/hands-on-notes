# Horizontal Scaling

Horizontal scaling is the process of increasing or decreasing application capacity by adding or removing multiple computing instances.

Instead of making one server more powerful, horizontal scaling distributes workloads across several servers.

For example, an application initially runs on two virtual machines. When traffic increases, additional VMs are added to handle incoming requests. When traffic decreases, unnecessary VMs can be removed.

Horizontal scaling is a fundamental concept in cloud computing because it enables applications to handle changing workloads while improving availability and fault tolerance.

It is commonly implemented using load balancers, auto scaling groups, managed instance groups, container orchestration platforms, and distributed application architectures.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Explain horizontal scaling.
* Understand how horizontal scaling works.
* Differentiate horizontal and vertical scaling.
* Understand scale-out and scale-in operations.
* Explain the role of load balancers.
* Understand stateless application architecture.
* Identify session management challenges.
* Understand distributed workload processing.
* Identify horizontal scaling limitations.
* Design a basic horizontally scalable application architecture.

# 🗁 What Is Horizontal Scaling?

Horizontal scaling, also called scaling out, increases system capacity by adding more instances of a resource.

These resources may include:

* Virtual machines.
* Application servers.
* Container replicas.
* Worker processes.
* Database nodes.
* Distributed storage nodes.

For example, consider an application running on one server:

```text
Initial Architecture

       Users
         |
         v
   Application VM
```

When traffic increases, additional application servers can be introduced:

```text
Horizontally Scaled Architecture

          Users
            |
            v
      Load Balancer
       /    |    \
      v     v     v
     VM1   VM2   VM3
```

The workload is distributed across multiple instances instead of depending on a single server.

# 🗁 How Horizontal Scaling Works

Horizontal scaling generally follows these steps:

1. An application receives incoming requests.
2. A load balancer distributes requests across available instances.
3. Monitoring systems observe workload demand.
4. Scaling policies determine whether additional capacity is required.
5. New instances are provisioned when scaling out.
6. New instances pass health checks before receiving traffic.
7. Unnecessary instances are removed during scale-in operations.

```mermaid
flowchart TD
    A["Incoming Requests"] --> B["Load Balancer"]
    B --> C["Application Instance 1"]
    B --> D["Application Instance 2"]
    B --> E["Application Instance 3"]

    F["Monitoring System"] --> G["Scaling Controller"]
    G --> H{"Capacity Required?"}

    H -->|Yes| I["Create Additional Instances"]
    H -->|No| J["Maintain Current Capacity"]

    I --> K["Health Checks"]
    K --> B

    J --> F
```

The objective is to increase available processing capacity while maintaining acceptable application performance.

# 🗁 Scale-Out

Scale-out means increasing capacity by adding more instances.

For example:

```text
Before Scale-Out

VM 1
VM 2

After Scale-Out

VM 1
VM 2
VM 3
VM 4
```

Scale-out is useful when:

* Application traffic increases.
* More concurrent requests must be processed.
* Background job queues grow.
* Additional worker capacity is required.
* Existing instances approach resource limits.

Horizontal scale-out generally requires the application to distribute work across multiple instances.

# 🗁 Scale-In

Scale-in means decreasing capacity by removing unnecessary instances.

For example:

```text
Before Scale-In

VM 1
VM 2
VM 3
VM 4

After Scale-In

VM 1
VM 2
```

Scale-in helps reduce infrastructure costs when workload demand decreases.

Before removing an instance, systems should consider:

* Active user connections.
* Running background jobs.
* In-flight requests.
* Persistent local data.
* Application shutdown procedures.
* Load balancer connection draining.

A safe scale-in operation should allow the instance to finish or transfer important work before termination.

# 🗁 Horizontal Scaling vs Vertical Scaling

Horizontal and vertical scaling are two different approaches to increasing infrastructure capacity.

**Horizontal Scaling**

Adds more instances to distribute workload.

**Vertical Scaling**

Increases the resources assigned to an existing instance, such as CPU, memory, or storage capacity.

| Feature | Horizontal Scaling | Vertical Scaling |
|---|---|---|
| Approach | Add more instances | Increase instance resources |
| Common operation | Scale out or scale in | Scale up or scale down |
| Architecture | Distributed | Usually centralized |
| Fault tolerance | Can improve with redundancy | Often limited by one instance |
| Maximum capacity | Depends on distributed design and quotas | Limited by available machine sizes |
| Application changes | May require distributed architecture | Often simpler |
| Operational complexity | Generally higher | Generally lower |
| Typical use | Web applications and distributed services | Databases and workloads requiring larger individual machines |

# 🗁 Horizontal Scaling Architecture

A horizontally scalable application typically contains multiple application instances behind a load balancer.

A common architecture includes:

* Client applications.
* DNS or an application entry point.
* Load balancer.
* Multiple application instances.
* Shared database.
* Distributed cache.
* Object storage.
* Monitoring and logging.

```mermaid
flowchart TD
    A["Users"] --> B["DNS"]
    B --> C["Load Balancer"]

    C --> D["Application VM 1"]
    C --> E["Application VM 2"]
    C --> F["Application VM 3"]

    D --> G["Shared Cache"]
    E --> G
    F --> G

    D --> H["Database"]
    E --> H
    F --> H

    D --> I["Object Storage"]
    E --> I
    F --> I

    J["Monitoring and Logging"] --> D
    J --> E
    J --> F
```

Shared services help application instances access common data and avoid relying on individual server-local resources.

# 🗁 Role of Load Balancing

Load balancing distributes incoming traffic across multiple application instances.

It is an essential component of many horizontal scaling architectures.

Common load balancing algorithms include:

**Round Robin**

Distributes requests sequentially across available servers.

```text
Request 1 → Server 1
Request 2 → Server 2
Request 3 → Server 3
Request 4 → Server 1
```

**Weighted Round Robin**

Distributes traffic according to configured server weights.

For example, a server with twice the weight of another server receives approximately twice as many requests under suitable conditions.

**Least Connections**

Directs new connections toward the server with the fewest active connections.

**IP Hash**

Uses client IP information to determine which server receives a request.

**Least Response Time**

Uses response-time and load information to select a suitable backend, where supported.

The appropriate algorithm depends on application behavior, request duration, session requirements, and load balancer capabilities.

# 🗁 Stateless Application Architecture

Stateless application design is an important characteristic of horizontally scalable systems.

A stateless application instance does not depend on its own local memory or filesystem to preserve essential user session state between requests.

Instead, shared or external services store persistent information.

For example:

* User sessions can be stored in Redis.
* Application data can be stored in a database.
* Uploaded files can be stored in object storage.
* Shared configuration can be stored in a centralized configuration service.

**Stateful application example**

```text
User Session
     |
     v
Application VM 1
     |
     v
Local Session Memory
```

If the next request reaches another VM, that instance may not have access to the original session.

**Stateless application example**

```text
                 Load Balancer
                  /         \
                 v           v
              VM 1          VM 2
                 \           /
                  v         v
                 Shared Session Store
```

Both instances can retrieve the same session information from a shared service.

Stateless design makes it easier to distribute requests and replace application instances.

# 🗁 Session Management in Horizontally Scaled Applications

Web applications often maintain user sessions to identify authenticated users and preserve interaction state.

When multiple application instances are used, session management must be designed carefully.

Common approaches include:

**Centralized Session Storage**

Sessions are stored in an external system such as Redis or a database.

Advantages:

* Any healthy application instance can access the session.
* Instances can be replaced without losing centralized session data.
* Load balancing does not require every request to reach the same VM.

**Token-Based Authentication**

Applications use signed tokens, such as JSON Web Tokens, to carry authentication claims.

Advantages:

* Reduces dependence on server-local session storage.
* Supports distributed application instances.
* Works well with API-based architectures.

Tokens still require careful expiration, revocation, signing-key management, and authorization design.

**Sticky Sessions**

A load balancer attempts to send requests from the same client to the same application instance.

Advantages:

* Can support legacy applications that rely on local session state.
* May reduce repeated session lookups.

Limitations:

* Requests become more dependent on a particular instance.
* Instance failures can interrupt user sessions.
* Traffic distribution may become uneven.

Sticky sessions are a compatibility technique, not a replacement for a properly shared session architecture.

# 🗁 Shared Storage and Data Management

Horizontally scaled application instances should avoid relying on independent local storage for important shared application data.

Consider an application with three instances.

If uploaded files are stored only on VM 1, requests handled by VM 2 or VM 3 may not be able to access them.

A better design uses shared storage.

Common options include:

* Object storage.
* Network file systems.
* Managed databases.
* Distributed caches.
* Distributed storage systems.

```mermaid
flowchart TD
    A["Application VM 1"] --> D["Shared Data Services"]
    B["Application VM 2"] --> D
    C["Application VM 3"] --> D

    D --> E["Database"]
    D --> F["Object Storage"]
    D --> G["Distributed Cache"]
```

Application instances should also handle concurrent updates, transaction consistency, and retry behavior correctly.

# 🗁 Horizontal Scaling for Background Workers

Horizontal scaling is not limited to web servers.

Background workers can also be scaled according to workload demand.

For example, an application may process image uploads through a message queue.

```mermaid
flowchart TD
    A["Application"] --> B["Message Queue"]
    B --> C["Worker 1"]
    B --> D["Worker 2"]
    B --> E["Worker 3"]

    C --> F["Processed Results"]
    D --> F
    E --> F
```

When the queue grows, additional workers can be created.

When the queue becomes smaller, unnecessary workers can be removed.

Useful scaling metrics include:

* Queue depth.
* Message processing rate.
* Average message age.
* Worker utilization.
* Processing failures.

Workers should support safe retries and idempotent processing where appropriate.

# 🗁 Horizontal Scaling and Database Architecture

Database scaling introduces additional design considerations.

Adding application servers does not automatically increase database capacity.

If every application instance sends requests to the same database, the database may become the bottleneck.

Common database scaling strategies include:

**Read Replicas**

Read replicas distribute eligible read workloads across additional database instances.

**Sharding**

Sharding divides data across multiple database nodes using a defined partitioning strategy.

**Partitioning**

Partitioning divides a database table or dataset into smaller logical or physical sections.

**Distributed Databases**

Distributed databases spread data and processing across multiple nodes.

**Connection Pooling**

Connection pooling manages reusable database connections to reduce connection overhead and control database connection counts.

A horizontally scaled application must consider database connection limits, transaction behavior, replication lag, and data consistency.

# 🗁 Horizontal Scaling with Containers

Containers make it easier to run multiple application instances using consistent deployment artifacts.

Container orchestration platforms can manage replicas and distribute workloads.

For example, Kubernetes uses Deployments to maintain a desired number of application Pods.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-application
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web-application
  template:
    metadata:
      labels:
        app: web-application
    spec:
      containers:
        - name: web
          image: nginx:stable
          ports:
            - containerPort: 80
```

Apply the deployment:

```bash
kubectl apply -f deployment.yaml
```

Inspect the Pods:

```bash
kubectl get pods -l app=web-application
```

Scale the deployment manually:

```bash
kubectl scale deployment web-application --replicas=5
```

Inspect the deployment:

```bash
kubectl get deployment web-application
```

This example demonstrates manual replica scaling. Kubernetes also supports automatic Pod scaling through the Horizontal Pod Autoscaler.

# 🗁 Horizontal Pod Autoscaling

Kubernetes Horizontal Pod Autoscaler (HPA) automatically adjusts the number of Pod replicas according to configured metrics.

Example:

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: web-application-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web-application
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

Apply the autoscaler:

```bash
kubectl apply -f hpa.yaml
```

Inspect its status:

```bash
kubectl get hpa
```

The HPA adjusts the desired number of replicas based on observed metrics and configured limits.

Resource metrics require a suitable metrics source, commonly the Kubernetes Metrics Server.

# 🗁 Horizontal Scaling and High Availability

Horizontal scaling can improve availability by distributing workloads across multiple instances.

If one application instance fails, other healthy instances may continue serving requests.

However, availability depends on the complete architecture.

Important considerations include:

* Multiple availability zones.
* Independent failure domains.
* Load balancer health checks.
* Redundant network paths.
* Shared database availability.
* Application retry behavior.
* Distributed storage reliability.
* Monitoring and alerting.

```mermaid
flowchart TD
    A["Users"] --> B["Highly Available Load Balancer"]

    B --> C["Availability Zone A"]
    B --> D["Availability Zone B"]

    C --> E["Application VM 1"]
    C --> F["Application VM 2"]

    D --> G["Application VM 3"]
    D --> H["Application VM 4"]

    E --> I["Shared Data Layer"]
    F --> I
    G --> I
    H --> I
```

Deploying instances across multiple failure domains reduces dependence on a single infrastructure location.

# 🗁 Advantages of Horizontal Scaling

* Increased processing capacity.
* Better workload distribution.
* Potentially improved fault tolerance.
* Support for large traffic volumes.
* Flexible infrastructure expansion.
* Compatibility with distributed application architectures.
* Easier replacement of individual application instances.
* Integration with managed auto scaling services.

# 🗁 Limitations of Horizontal Scaling

* Increased architectural complexity.
* More infrastructure components to manage.
* Distributed state management challenges.
* Network communication overhead.
* Data consistency considerations.
* Load balancing requirements.
* Potential database bottlenecks.
* More complicated debugging and monitoring.
* Application compatibility requirements.

Horizontal scaling is not automatically the best choice for every workload.

Some applications depend on local state, specialized hardware, or software licensing models that make horizontal scaling difficult.

# 🗁 Common Horizontal Scaling Problems

| Problem | Cause | Possible Solution |
|---|---|---|
| Uneven traffic distribution | Unsuitable load balancing algorithm | Review balancing policy and backend health |
| Lost user sessions | Sessions stored locally | Use shared session storage or token-based authentication |
| Database overload | More application instances create additional database traffic | Optimize queries and scale database capacity |
| Duplicate background jobs | Multiple workers process the same message | Use idempotency and appropriate queue acknowledgment |
| Shared file access failures | Files stored on individual VMs | Use shared storage |
| Slow instance initialization | Application startup takes too long | Optimize images and initialization |
| Connection exhaustion | Too many instances create too many database connections | Configure connection pooling and limits |
| Scale-in interruptions | Instances terminate during active requests | Use connection draining and graceful shutdown |
| Inconsistent configuration | Instances use different application settings | Use centralized configuration and immutable deployments |
| Single-zone failure | All instances share one failure domain | Distribute instances across availability zones |

# 🗁 Horizontal Scaling Best Practices

* Design application instances to be stateless where practical.
* Use load balancers to distribute traffic.
* Store persistent application data outside individual application VMs.
* Use centralized session management.
* Deploy across multiple availability zones when appropriate.
* Configure meaningful health checks.
* Use graceful shutdown and connection draining.
* Monitor application-level and infrastructure-level metrics.
* Protect shared databases from excessive connection growth.
* Make background job processing safe for retries.
* Use immutable or consistently configured deployment artifacts.
* Test application behavior when individual instances fail.
* Monitor traffic distribution and backend saturation.
* Configure minimum and maximum capacity appropriately.
* Avoid assuming that adding application servers solves every bottleneck.

# 🗁 Practical Lab: Horizontal Scaling with Kubernetes

This lab demonstrates horizontal scaling using a Kubernetes Deployment.

**Requirements**

* A working Kubernetes cluster.
* `kubectl` installed and configured.
* Permission to create Deployments and Services.
* A container image registry accessible to the cluster.

**Step 1: Create a deployment**

Create a file named `deployment.yaml`.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: horizontal-demo
spec:
  replicas: 2
  selector:
    matchLabels:
      app: horizontal-demo
  template:
    metadata:
      labels:
        app: horizontal-demo
    spec:
      containers:
        - name: nginx
          image: nginx:stable
          ports:
            - containerPort: 80
```

**Step 2: Deploy the application**

```bash
kubectl apply -f deployment.yaml
```

**Step 3: Inspect running Pods**

```bash
kubectl get pods -l app=horizontal-demo
```

You should see two application Pods.

**Step 4: Increase the replica count**

```bash
kubectl scale deployment horizontal-demo --replicas=5
```

**Step 5: Verify scale-out**

```bash
kubectl get deployment horizontal-demo
```

```bash
kubectl get pods -l app=horizontal-demo
```

You should see five desired replicas when all Pods are successfully created.

**Step 6: Create a Service**

Create `service.yaml`.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: horizontal-demo-service
spec:
  selector:
    app: horizontal-demo
  ports:
    - port: 80
      targetPort: 80
  type: ClusterIP
```

Apply it:

```bash
kubectl apply -f service.yaml
```

**Step 7: Inspect the Service**

```bash
kubectl get service horizontal-demo-service
```

Inspect its endpoints:

```bash
kubectl get endpointslices \
  -l kubernetes.io/service-name=horizontal-demo-service
```

**Step 8: Reduce the replica count**

```bash
kubectl scale deployment horizontal-demo --replicas=2
```

**Step 9: Verify scale-in**

```bash
kubectl get deployment horizontal-demo
```

**Step 10: Clean up**

```bash
kubectl delete service horizontal-demo-service
```

```bash
kubectl delete deployment horizontal-demo
```

**Lab Outcome**

You have deployed an application, increased its replica count, exposed it through a Kubernetes Service, reduced its replica count, and observed horizontal scaling operations.

# 🗁 Knowledge Check

1. What is horizontal scaling?
2. Why is horizontal scaling called scale-out?
3. What happens during scale-in?
4. How does horizontal scaling differ from vertical scaling?
5. What is the role of a load balancer?
6. What is round-robin load balancing?
7. What is least-connections load balancing?
8. Why is stateless application design useful?
9. What problems can occur when sessions are stored in local memory?
10. What is centralized session storage?
11. What are sticky sessions?
12. Why should important application files not depend on individual VM storage?
13. How can background workers be horizontally scaled?
14. Why must database capacity be considered when adding application instances?
15. What is a database read replica?
16. What is database sharding?
17. How do Kubernetes Deployments support horizontal scaling?
18. What is the Kubernetes Horizontal Pod Autoscaler?
19. Why are health checks important?
20. How can horizontal scaling improve fault tolerance?
21. Does horizontal scaling automatically guarantee high availability?
22. What is connection draining?
23. Why should application instances be distributed across availability zones?
24. What problems can arise during scale-in?
25. Which application characteristics make horizontal scaling easier?

# 🗁 Official Documentation

* [AWS Elastic Load Balancing](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/what-is-load-balancing.html)
* [AWS EC2 Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html)
* [Azure Load Balancer](https://learn.microsoft.com/azure/load-balancer/load-balancer-overview)
* [Azure Virtual Machine Scale Sets](https://learn.microsoft.com/azure/virtual-machine-scale-sets/overview)
* [Google Cloud Load Balancing](https://cloud.google.com/load-balancing/docs/load-balancing-overview)
* [Google Cloud Managed Instance Groups](https://cloud.google.com/compute/docs/instance-groups)
* [Kubernetes Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
* [Kubernetes Horizontal Pod Autoscaling](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/)
* [Kubernetes Services](https://kubernetes.io/docs/concepts/services-networking/service/)
