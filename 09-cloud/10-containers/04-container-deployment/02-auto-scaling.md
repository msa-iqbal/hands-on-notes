# Container Auto Scaling

Container auto scaling is the process of automatically adjusting container application capacity according to workload demand.

Applications experience changing traffic patterns. A web application may receive a small number of requests during normal hours and experience a sudden traffic increase during peak periods.

Without scaling, an application may suffer from:

* Slow response times.
* Increased request failures.
* Resource exhaustion.
* Unnecessary infrastructure costs.
* Poor user experience.

Auto scaling helps maintain application performance by increasing or decreasing resources according to defined metrics, policies, and workload requirements.

Cloud container platforms provide different scaling mechanisms, including:

* Horizontal Pod Autoscaling.
* Vertical Pod Autoscaling.
* Cluster Autoscaling.
* Event-driven scaling.
* Request-based scaling.
* Scheduled scaling.
* Queue-based scaling.

# 🗁 Learning Objectives

By the end of this document, you should understand:

* Container scaling fundamentals.
* Horizontal and vertical scaling.
* Kubernetes autoscaling components.
* CPU and memory-based scaling.
* Cluster node scaling.
* Event-driven autoscaling.
* Cloud container platform scaling.
* Scaling policies and configuration.
* Monitoring and troubleshooting scaling behavior.
* Cost optimization through auto scaling.

# 🗁 What Is Container Auto Scaling?

Container auto scaling automatically changes application or infrastructure capacity to match workload demand.

For example, consider an application running three replicas.

When traffic increases, the scaling system may increase the number of replicas to eight.

When traffic decreases, it may reduce the replicas to three.

```mermaid
flowchart TD
    A["Incoming Workload"] --> B["Collect Metrics"]
    B --> C["Evaluate Scaling Policy"]
    C --> D{"Capacity Required?"}
    D -->|Increase| E["Scale Out"]
    D -->|Decrease| F["Scale In"]
    D -->|No Change| G["Maintain Capacity"]
    E --> H["Updated Application Capacity"]
    F --> H
    G --> H
```

The goal is to provide sufficient capacity without maintaining unnecessary resources.

# 🗁 Scaling Fundamentals

Scaling can happen at different infrastructure levels.

| Scaling Level | What Changes | Example |
|---|---|---|
| Application | Number of application instances | Increase API replicas from 3 to 8 |
| Container | CPU and memory allocation | Increase memory request |
| Node | Number of worker nodes | Add another Kubernetes node |
| Service | Platform-managed compute capacity | Increase Cloud Run instances |
| Infrastructure | Overall supporting resources | Increase database or network capacity |

Application scaling and infrastructure scaling are related but not identical.

Increasing Pod replicas does not automatically guarantee that the cluster has enough CPU and memory to schedule them.

# 🗁 Horizontal Scaling

Horizontal scaling changes the number of application instances.

It is also called scaling out or scaling in.

**Scale out**

Add more application instances to handle increased demand.

**Scale in**

Remove unnecessary instances when demand decreases.

```mermaid
flowchart TB
    A["Application"] --> B["3 Replicas"]
    B --> C["Traffic Increases"]
    C --> D["8 Replicas"]
    D --> E["Traffic Decreases"]
    E --> F["3 Replicas"]
```

Advantages:

* Supports increased concurrent traffic.
* Improves workload distribution.
* Can improve availability when replicas are distributed across failure domains.
* Works well for stateless applications.

Limitations:

* Requires suitable application architecture.
* Adds scheduling and networking overhead.
* Stateful applications may need additional coordination.
* Scaling can be limited by infrastructure capacity.

# 🗁 Vertical Scaling

Vertical scaling changes the resources allocated to an application instance.

For example:

* Increase CPU allocation.
* Increase memory allocation.
* Change the underlying machine type.
* Increase container resource requests and limits.

```mermaid
flowchart TD
    A["Application Container"] --> B["Initial Resources"]
    B --> C["Increase CPU and Memory"]
    C --> D["Higher Resource Capacity"]
```

Advantages:

* Can improve performance for resource-intensive applications.
* May be easier than distributing workloads across many replicas.
* Useful for applications that cannot easily run multiple instances.

Limitations:

* Infrastructure has maximum resource limits.
* Larger instances may cost more.
* Some changes require restarting or recreating workloads.
* Does not automatically improve application-level concurrency.

# 🗁 Horizontal vs Vertical Scaling

| Feature | Horizontal Scaling | Vertical Scaling |
|---|---|---|
| Method | Add or remove instances | Increase or decrease instance resources |
| Capacity | Distributed across instances | Concentrated in larger instances |
| Availability | Can improve with multiple replicas | Does not inherently provide redundancy |
| Resource limit | Depends on available cluster capacity | Limited by supported instance size |
| Application design | Usually benefits from stateless architecture | Can support some tightly coupled workloads |
| Example | 3 Pods to 8 Pods | 1 CPU to 4 CPUs |

Many production systems combine both approaches.

# 🗁 Kubernetes Autoscaling Architecture

Kubernetes provides several autoscaling mechanisms.

Important components include:

* Horizontal Pod Autoscaler (HPA).
* Vertical Pod Autoscaler (VPA).
* Cluster Autoscaler.
* Metrics Server.
* Custom metrics adapters.
* External metrics integrations.

```mermaid
flowchart TB
    APP["Application Pods"] --> METRICS["Metrics Collection"]
    METRICS --> HPA["Horizontal Pod Autoscaler"]
    HPA --> REPLICAS["Desired Pod Replicas"]

    REPLICAS --> SCHED["Kubernetes Scheduler"]
    SCHED --> NODES["Available Nodes"]

    NODES --> CA["Cluster Autoscaler"]
    CA --> CAPACITY["Node Pool Capacity"]

    METRICS --> VPA["Vertical Pod Autoscaler"]
    VPA --> RESOURCES["Pod Resource Recommendations"]
```

Each component controls a different aspect of scaling.

# 🗁 Horizontal Pod Autoscaler

Horizontal Pod Autoscaler automatically adjusts the number of Pods in a Kubernetes workload.

HPA commonly uses:

* CPU utilization.
* Memory utilization.
* Custom metrics.
* External metrics.

For example, an HPA can increase the number of API replicas when average CPU utilization exceeds a configured target.

HPA requires suitable metrics to make scaling decisions.

# 🗁 HPA Configuration

Example Deployment:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-server
spec:
  replicas: 2
  selector:
    matchLabels:
      app: api-server
  template:
    metadata:
      labels:
        app: api-server
    spec:
      containers:
        - name: api
          image: nginx:stable
          resources:
            requests:
              cpu: 200m
              memory: 128Mi
            limits:
              cpu: 500m
              memory: 256Mi
```

The CPU request is important because HPA CPU utilization is calculated relative to the requested CPU resources.

Create an HPA:

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: api-server-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: api-server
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

Apply the configurations:

```bash
kubectl apply -f deployment.yaml
kubectl apply -f hpa.yaml
```

Check autoscaling status:

```bash
kubectl get hpa
kubectl describe hpa api-server-hpa
```

Check replica count:

```bash
kubectl get deployment api-server
kubectl get pods
```

# 🗁 HPA Scaling Calculation

HPA uses observed metrics and the target utilization to calculate a desired replica count.

A simplified formula is:

\[
DesiredReplicas =
\left\lceil
CurrentReplicas \times
\frac{CurrentMetric}{TargetMetric}
\right\rceil
\]

Example:

* Current replicas: 4
* Current CPU utilization: 90%
* Target CPU utilization: 60%

\[
DesiredReplicas =
\left\lceil 4 \times \frac{90}{60} \right\rceil
\]

\[
DesiredReplicas = 6
\]

The controller also considers configured minimum and maximum replicas, scaling tolerance, stabilization, and other control behavior.

# 🗁 Memory-Based HPA

HPA can also scale workloads based on memory utilization.

Example:

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: memory-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: memory-app
  minReplicas: 2
  maxReplicas: 8
  metrics:
    - type: Resource
      resource:
        name: memory
        target:
          type: Utilization
          averageUtilization: 75
```

Memory-based scaling needs careful design.

Unlike CPU usage, memory consumption may remain high even after traffic decreases. This can lead to delayed scale-in behavior.

# 🗁 Custom Metrics Autoscaling

Applications sometimes need scaling metrics beyond CPU and memory.

Examples include:

* Requests per second.
* Active HTTP connections.
* Queue message count.
* Request latency.
* Number of active jobs.
* Application-specific workload measurements.

Custom metrics can be exposed through supported Kubernetes metrics integrations.

Example HPA using a custom Pods metric:

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: request-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web-app
  minReplicas: 2
  maxReplicas: 12
  metrics:
    - type: Pods
      pods:
        metric:
          name: requests_per_second
        target:
          type: AverageValue
          averageValue: "100"
```

This example assumes the required custom metrics adapter and metric are available.

# 🗁 Vertical Pod Autoscaler

Vertical Pod Autoscaler adjusts or recommends CPU and memory resource requests for containers.

VPA can help applications that have variable resource requirements.

Common VPA operating modes include:

| Mode | Behavior |
|---|---|
| Off | Provides recommendations without automatically applying them. |
| Initial | Applies recommendations when Pods are created. |
| Recreate | Can update resource requests by recreating Pods. |
| InPlaceOrRecreate | Uses in-place resource updates where supported, otherwise may recreate Pods. |

Actual support depends on the VPA version, Kubernetes capabilities, and cluster configuration.

Example VPA resource:

```yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: api-vpa
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: api-server
  updatePolicy:
    updateMode: "Off"
```

Inspect VPA recommendations:

```bash
kubectl describe vpa api-vpa
```

VPA is an additional component that must be installed and configured where it is not provided by the platform.

Avoid using HPA and VPA to independently control the same CPU or memory resource signals without a deliberate coordination strategy. Their decisions can conflict.

# 🗁 Cluster Autoscaler

Cluster Autoscaler adjusts the number of worker nodes according to workload scheduling requirements.

For example, if Kubernetes cannot schedule Pods because available nodes do not have sufficient capacity, Cluster Autoscaler may add nodes to a supported node group.

When nodes become underutilized and their workloads can be safely moved elsewhere, it may remove unnecessary nodes.

```mermaid
flowchart TD
    A["New Application Pods"] --> B["Kubernetes Scheduler"]
    B --> C{"Can Pods Be Scheduled?"}
    C -->|Yes| D["Run Pods"]
    C -->|No| E["Cluster Autoscaler"]
    E --> F["Increase Node Capacity"]
    F --> B
    D --> G["Workload Demand Decreases"]
    G --> H["Evaluate Underutilized Nodes"]
    H --> I["Remove Eligible Nodes"]
```

Cluster Autoscaler depends on the cloud provider integration and supported node pool configuration.

# 🗁 Cluster Autoscaling vs HPA

| Feature | HPA | Cluster Autoscaler |
|---|---|---|
| Scaling target | Pods | Worker nodes |
| Main purpose | Application capacity | Infrastructure capacity |
| Trigger | Workload metrics | Scheduling and node utilization conditions |
| Scale-out result | More replicas | More nodes |
| Scale-in result | Fewer replicas | Fewer nodes |
| Example | 3 Pods to 7 Pods | 2 nodes to 4 nodes |

HPA and Cluster Autoscaler often work together.

HPA increases the number of Pods, and Cluster Autoscaler can add nodes if existing infrastructure cannot schedule them.

# 🗁 Scaling Policies and Stabilization

Scaling systems need policies to avoid unnecessary or unstable capacity changes.

Important concepts include:

**Minimum replicas**

The lowest number of application instances allowed.

**Maximum replicas**

The highest number of application instances allowed.

**Scale-up policy**

Controls how quickly additional capacity can be added.

**Scale-down policy**

Controls how quickly unnecessary capacity can be removed.

**Stabilization window**

Prevents rapid scaling decisions caused by short-lived metric fluctuations.

Example HPA behavior:

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: api-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: api-server
  minReplicas: 2
  maxReplicas: 15
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 65
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 0
      policies:
        - type: Pods
          value: 4
          periodSeconds: 60
    scaleDown:
      stabilizationWindowSeconds: 300
      policies:
        - type: Percent
          value: 25
          periodSeconds: 60
```

This example allows faster scale-up and more conservative scale-down behavior.

# 🗁 Event-Driven Autoscaling

Event-driven autoscaling changes application capacity according to incoming events rather than relying only on CPU or memory.

Examples include:

* Queue message count.
* Pending background jobs.
* Stream processing backlog.
* Database change events.
* Scheduled tasks.
* External service metrics.

A common Kubernetes solution is KEDA (Kubernetes Event-driven Autoscaling).

KEDA integrates external event sources with Kubernetes scaling mechanisms.

```mermaid
flowchart TD
    PRODUCER["Message Producer"] --> QUEUE["Message Queue"]
    QUEUE --> METRICS["Queue Metrics"]
    METRICS --> KEDA["KEDA Scaler"]
    KEDA --> HPA["Kubernetes HPA"]
    HPA --> WORKERS["Worker Pods"]
    WORKERS --> QUEUE
```

Event-driven scaling is useful for asynchronous workloads where CPU utilization may not accurately represent the amount of pending work.

# 🗁 KEDA Example

The following example demonstrates scaling a worker Deployment according to the number of messages in an Azure Storage Queue.

It assumes KEDA is installed and the required Azure identity and queue configuration are available.

Example ScaledObject:

```yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: queue-worker-scaler
spec:
  scaleTargetRef:
    name: queue-worker
  minReplicaCount: 0
  maxReplicaCount: 20
  triggers:
    - type: azure-queue
      metadata:
        queueName: jobs
        queueLength: "10"
        connectionFromEnv: AZURE_STORAGE_CONNECTION_STRING
```

The exact authentication configuration should use the supported KEDA authentication mechanisms for the environment.

Apply the resource:

```bash
kubectl apply -f scaled-object.yaml
```

Inspect scaling resources:

```bash
kubectl get scaledobjects
kubectl get hpa
kubectl get pods
```

# 🗁 Scheduled Autoscaling

Some applications experience predictable demand patterns.

Examples include:

* Business applications used during office hours.
* E-commerce platforms with predictable promotions.
* Batch processing performed at night.
* Reporting workloads running at scheduled intervals.

Scheduled scaling adjusts capacity according to time-based policies.

```mermaid
flowchart LR
    A["Scheduled Time"] --> B["Scaling Policy"]
    B --> C["Increase Minimum Capacity"]
    C --> D["Peak Workload"]
    D --> E["Reduce Capacity"]
    E --> F["Normal Workload"]
```

Scheduled scaling can be implemented through:

* Cloud-native scheduled scaling features.
* Kubernetes CronJobs that interact with supported scaling resources.
* Automation workflows.
* External scaling controllers.

Scheduled scaling should complement reactive autoscaling rather than replace it when unexpected traffic is possible.

# 🗁 Request-Based Autoscaling

Request-based autoscaling uses incoming requests or concurrency to determine application capacity.

This approach is useful for HTTP applications and serverless container services.

Examples include:

* Requests per instance.
* Concurrent requests.
* Active connections.
* Request queue depth.

Google Cloud Run supports request-based autoscaling and concurrency configuration.

Azure Container Apps supports scaling rules based on HTTP traffic and other supported metrics.

The scaling behavior and available controls depend on the selected service.

# 🗁 Scale to Zero

Scale to zero means reducing the number of running application instances to zero when no work is required.

This is useful for:

* Development environments.
* Infrequently used APIs.
* Background workers.
* Event-driven processing.
* Scheduled workloads.

```mermaid
flowchart TD
    A["No Incoming Work"] --> B["Scale to Zero"]
    B --> C["New Request or Event"]
    C --> D["Start Application Instance"]
    D --> E["Process Work"]
    E --> F{"More Work?"}
    F -->|Yes| E
    F -->|No| B
```

Benefits:

* Reduced idle compute costs.
* Efficient use of resources.
* Suitable for intermittent workloads.

Limitations:

* Cold-start latency.
* Startup dependency delays.
* Potential queue processing delays.
* Not appropriate for every latency-sensitive application.

Scale-to-zero support is platform-specific and may require minimum replica or instance settings.

# 🗁 Autoscaling on AWS Container Platforms

AWS provides different scaling capabilities depending on the container platform.

**Amazon ECS**

ECS services can integrate with Application Auto Scaling.

Common scaling policies include:

* Target tracking.
* Step scaling.
* Scheduled scaling.
* Predictive scaling where supported.

Common metrics include CPU utilization, memory utilization, and load balancer request count.

**Amazon EKS**

EKS supports Kubernetes autoscaling components such as:

* Horizontal Pod Autoscaler.
* Vertical Pod Autoscaler.
* Cluster Autoscaler.
* Karpenter.
* KEDA.

Karpenter provisions compute capacity based on unscheduled Pod requirements and its configured constraints.

**AWS Fargate**

Fargate provides serverless compute for supported ECS tasks and EKS Pods. Application-level scaling is controlled through the respective orchestration platform rather than by manually managing Fargate hosts.

# 🗁 Autoscaling on Azure Container Platforms

Azure provides several container scaling options.

**Azure Kubernetes Service**

AKS supports:

* Horizontal Pod Autoscaler.
* Vertical Pod Autoscaler capabilities.
* Cluster Autoscaler.
* KEDA integration.
* Node pool scaling.

**Azure Container Apps**

Container Apps supports scaling based on:

* HTTP requests.
* CPU and memory.
* Event sources.
* KEDA-based scaling rules.

Container Apps can scale supported applications down to zero instances.

**Azure Container Instances**

ACI provides container instance execution, but it does not provide the same Kubernetes autoscaling architecture as AKS. Scaling is generally handled through application automation or orchestration around container groups.

# 🗁 Autoscaling on Google Cloud Container Platforms

Google Cloud offers several scaling mechanisms.

**Google Kubernetes Engine**

GKE supports:

* Horizontal Pod Autoscaler.
* Vertical Pod Autoscaler.
* Cluster Autoscaler.
* Node auto-provisioning in supported configurations.
* Autopilot-managed resource provisioning.

**Cloud Run**

Cloud Run automatically scales service instances according to incoming request demand and configured concurrency and instance limits.

It can scale to zero when configured and supported by the service settings.

**Google Compute Engine**

Compute Engine managed instance groups support autoscaling based on configured signals. These groups can provide infrastructure capacity for container workloads using an appropriate deployment architecture.

# 🗁 Container Autoscaling Comparison

| Platform | Application Scaling | Infrastructure Scaling |
|---|---|---|
| Amazon ECS | ECS Service Auto Scaling | Capacity providers and supported compute capacity scaling |
| Amazon EKS | HPA, VPA, KEDA | Cluster Autoscaler, Karpenter |
| Azure AKS | HPA, VPA, KEDA | Cluster Autoscaler |
| Azure Container Apps | HTTP, event, and metric-based scaling | Managed platform infrastructure |
| Google GKE | HPA, VPA | Cluster Autoscaler and managed provisioning |
| Google Cloud Run | Request and instance-based scaling | Managed platform infrastructure |

# 🗁 Autoscaling and Resource Requests

Kubernetes uses resource requests and limits to manage container resources.

**CPU request**

The CPU amount used for scheduling and as the utilization baseline for CPU-based HPA metrics.

**CPU limit**

The maximum CPU usage allowed by the container's configuration.

**Memory request**

The memory amount used by the scheduler when placing Pods.

**Memory limit**

The maximum memory allocation allowed before the container may be terminated due to exceeding its limit.

Example:

```yaml
resources:
  requests:
    cpu: 250m
    memory: 256Mi
  limits:
    cpu: "1"
    memory: 512Mi
```

Poorly configured resource requests can lead to incorrect scaling behavior, scheduling problems, or resource contention.

# 🗁 Autoscaling and Load Testing

Load testing helps validate scaling behavior before production deployment.

Important measurements include:

* Requests per second.
* Average response time.
* P95 and P99 latency.
* CPU utilization.
* Memory utilization.
* Replica count.
* Node count.
* Error rate.
* Scaling delay.

A basic test can be performed using a load-testing tool such as k6, Locust, or Apache JMeter.

Example k6 script:

```javascript
import http from "k6/http";
import { sleep } from "k6";

export const options = {
  vus: 50,
  duration: "2m",
};

export default function () {
  http.get("http://YOUR_APPLICATION_ENDPOINT");
  sleep(1);
}
```

Run the test:

```bash
k6 run load-test.js
```

Observe application scaling:

```bash
kubectl get hpa --watch
```

Check Pod count:

```bash
kubectl get pods --watch
```

Use a controlled test environment and ensure the workload does not unintentionally affect production systems.

# 🗁 Autoscaling Monitoring

Autoscaling should be monitored continuously.

Important signals include:

| Signal | Why It Matters |
|---|---|
| Desired replicas | Shows the requested application capacity. |
| Current replicas | Shows actual running capacity. |
| CPU utilization | Indicates processing pressure. |
| Memory utilization | Indicates memory pressure. |
| Pending Pods | Indicates scheduling or capacity problems. |
| Node count | Shows infrastructure scaling. |
| Queue backlog | Indicates unprocessed asynchronous work. |
| Scaling events | Explains capacity changes. |
| Response latency | Shows user-facing performance. |
| Error rate | Identifies application failures. |

Useful Kubernetes commands:

```bash
kubectl get hpa
kubectl describe hpa HPA_NAME
kubectl get pods
kubectl get nodes
kubectl top pods
kubectl top nodes
kubectl get events --sort-by=.metadata.creationTimestamp
```

# 🗁 Common Autoscaling Problems

**HPA shows unknown metrics**

Possible causes:

* Metrics Server is unavailable.
* Custom metrics adapter is misconfigured.
* Resource requests are missing.
* Metrics collection is delayed.

Investigate:

```bash
kubectl get hpa
kubectl describe hpa HPA_NAME
kubectl top pods
kubectl get pods -n kube-system
```

**Pods remain Pending after scale-out**

Possible causes:

* Insufficient node capacity.
* Node pool maximum size reached.
* Resource requests are too large.
* Node selectors or taints prevent scheduling.

Investigate:

```bash
kubectl get pods
kubectl describe pod POD_NAME
kubectl get nodes
```

**Application does not scale down**

Possible causes:

* Minimum replica count is too high.
* Metrics remain above the scaling target.
* Scale-down stabilization delays removal.
* Pod disruption or scheduling constraints prevent node removal.
* Background workloads keep instances active.

Investigate:

```bash
kubectl describe hpa HPA_NAME
kubectl get hpa
kubectl get pods
```

**Scaling happens too slowly**

Possible causes:

* Metric collection intervals.
* Long application startup time.
* Slow node provisioning.
* Image download delays.
* Conservative scaling policies.

Possible improvements:

* Optimize application startup.
* Pre-pull images where appropriate.
* Adjust scaling policies.
* Maintain suitable minimum capacity.
* Use scheduled scaling for predictable peaks.

**Repeated scale-up and scale-down**

This behavior is often called scaling oscillation or flapping.

Possible causes:

* Noisy metrics.
* Aggressive scaling thresholds.
* Insufficient stabilization.
* Application workloads changing rapidly.

Use suitable stabilization windows, scaling policies, and metric smoothing.

# 🗁 Autoscaling Best Practices

* Set realistic minimum and maximum replica counts.
* Configure CPU and memory requests.
* Use HPA for suitable workload metrics.
* Use VPA for resource recommendations or supported resource updates.
* Use Cluster Autoscaler or platform-managed capacity provisioning.
* Use event-driven scaling for queue-based workloads.
* Configure scale-down stabilization.
* Monitor scaling latency.
* Load-test scaling behavior.
* Keep sufficient capacity for critical services.
* Design applications for horizontal scaling where possible.
* Avoid scaling based on misleading metrics.
* Monitor downstream database and API capacity.
* Set budgets and cost alerts.
* Test failure and recovery scenarios.

# 🗁 Practical Lab: Configure Kubernetes Autoscaling

**Objective**

Deploy a sample application and configure CPU-based horizontal autoscaling.

**Step 1: Create a Deployment**

```bash
kubectl create deployment autoscale-demo \
  --image=registry.k8s.io/hpa-example
```

**Step 2: Set resource requests**

```bash
kubectl set resources deployment autoscale-demo \
  --requests=cpu=200m,memory=64Mi
```

**Step 3: Expose the application internally**

```bash
kubectl expose deployment autoscale-demo \
  --port=80
```

**Step 4: Create an HPA**

```bash
kubectl autoscale deployment autoscale-demo \
  --cpu-percent=50 \
  --min=1 \
  --max=10
```

**Step 5: Verify the HPA**

```bash
kubectl get hpa
kubectl describe hpa autoscale-demo
```

**Step 6: Generate test traffic**

```bash
kubectl run load-generator \
  --image=busybox \
  --restart=Never \
  -- /bin/sh -c "while true; do wget -q -O- http://autoscale-demo; done"
```

**Step 7: Observe scaling**

```bash
kubectl get hpa --watch
```

In another terminal:

```bash
kubectl get pods --watch
```

**Step 8: Stop the load generator**

```bash
kubectl delete pod load-generator
```

**Step 9: Observe scale-down**

```bash
kubectl get hpa --watch
```

Scale-down may take time because of metric collection and stabilization behavior.

**Step 10: Clean up**

```bash
kubectl delete service autoscale-demo
kubectl delete deployment autoscale-demo
kubectl delete hpa autoscale-demo
```

# 🗁 Knowledge Check

1. What is container auto scaling?
2. What is the difference between horizontal and vertical scaling?
3. What is the purpose of Horizontal Pod Autoscaler?
4. Why are CPU resource requests important for CPU-based HPA?
5. What is Vertical Pod Autoscaler?
6. What does Cluster Autoscaler manage?
7. How do HPA and Cluster Autoscaler work together?
8. What is event-driven autoscaling?
9. What is KEDA?
10. What is scale-to-zero?
11. What is a scaling stabilization window?
12. Why can memory-based scaling behave differently from CPU-based scaling?
13. Which metrics should be monitored during load testing?
14. What can cause Pods to remain Pending after HPA scales out?
15. Why should database capacity be considered when scaling application replicas?

# 🗁 Summary

Container auto scaling dynamically adjusts application and infrastructure capacity according to workload demand.

The major scaling mechanisms include:

* Horizontal Pod Autoscaler.
* Vertical Pod Autoscaler.
* Cluster Autoscaler.
* Event-driven autoscaling.
* Scheduled scaling.
* Request-based scaling.
* Scale-to-zero.

Effective autoscaling requires accurate resource requests, reliable metrics, suitable scaling policies, sufficient infrastructure capacity, and continuous monitoring.

A well-designed autoscaling system balances performance, availability, responsiveness, and infrastructure cost.
