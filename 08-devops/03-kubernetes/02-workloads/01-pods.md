# Kubernetes Pods

A Pod is the smallest deployable unit in Kubernetes. It represents one or more containers that run together on the same node and share network and storage resources.

Kubernetes does not normally deploy containers directly. Instead, it schedules Pods onto worker nodes, where the kubelet coordinates their execution through the container runtime.

Understanding Pods is fundamental to Kubernetes because Deployments, ReplicaSets, StatefulSets, Jobs, and other workload resources ultimately manage or create Pods.

# 🗁 What Is a Pod?

A Pod is a Kubernetes API object that represents a group of one or more tightly coupled containers.

Containers inside the same Pod share:

* A network namespace.
* The same Pod IP address.
* A port space.
* Configured shared volumes.
* A lifecycle managed as a single scheduling unit.

A Pod is scheduled onto one node and cannot be split across multiple nodes.

Most Pods contain a single application container. Multi-container Pods are useful when containers must cooperate closely, such as an application container working alongside a logging or proxy sidecar.

# 🗁 Pod Architecture

A Pod provides an execution environment for its containers.

```mermaid id="d0s8mj"
flowchart TB
    NODE["Kubernetes Worker Node"]

    subgraph POD["Pod"]
        NET["Shared Network Namespace"]
        APP["Application Container"]
        SIDE["Sidecar Container"]
        VOL[("Shared Volume")]

        APP --- NET
        SIDE --- NET
        APP --- VOL
        SIDE --- VOL
    end

    NODE --> POD
```

Containers in a Pod share networking and can communicate through `localhost`.

They can also access shared storage when the same volume is mounted into multiple containers.

# 🗁 Why Kubernetes Uses Pods

Pods provide a consistent abstraction for running application processes.

They allow Kubernetes to:

* Schedule related containers together.
* Manage containers as one workload unit.
* Provide a shared network identity.
* Attach shared storage.
* Apply resource requirements.
* Configure health checks.
* Manage workload lifecycle.

The Pod abstraction also allows Kubernetes to support different container runtimes without exposing runtime-specific details to application deployment configurations.

# 🗁 Creating a Basic Pod

A Pod can be created using a YAML manifest.

Example:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: nginx-pod

spec:
  containers:
    - name: nginx
      image: nginx:stable

      ports:
        - containerPort: 80
```

Save the file as `pod.yaml`.

Create the Pod:

```bash
kubectl apply -f pod.yaml
```

Check its status:

```bash
kubectl get pods
```

Display detailed information:

```bash
kubectl describe pod nginx-pod
```

Delete the Pod:

```bash
kubectl delete pod nginx-pod
```

# 🗁 Pod YAML Structure

A typical Pod manifest contains four main sections.

| Field | Purpose |
|---|---|
| apiVersion | Defines the Kubernetes API version |
| kind | Specifies the resource type |
| metadata | Defines the Pod name, labels, and annotations |
| spec | Describes the desired Pod configuration |

Example:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: web-pod

  labels:
    app: web
    environment: development

spec:
  containers:
    - name: web
      image: nginx:stable
      imagePullPolicy: IfNotPresent

      ports:
        - name: http
          containerPort: 80
          protocol: TCP
```

The `spec` section can contain additional configuration for containers, volumes, scheduling, security, networking, and lifecycle management.

# 🗁 Pod Metadata

Metadata identifies and organizes Kubernetes resources.

Important metadata fields include:

* `name`: Identifies the Pod.
* `namespace`: Defines the resource namespace.
* `labels`: Provides key-value identifiers.
* `annotations`: Stores additional metadata.
* `uid`: Unique identifier assigned by Kubernetes.
* `creationTimestamp`: Resource creation time.

Example:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: backend-pod
  namespace: development

  labels:
    app: backend
    tier: application

  annotations:
    description: Backend application Pod

spec:
  containers:
    - name: backend
      image: nginx:stable
```

Inspect metadata:

```bash
kubectl get pod backend-pod -n development -o yaml
```

# 🗁 Pod Containers

A Pod can contain one or multiple containers.

A single-container Pod is the most common deployment pattern.

Example:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: single-container-pod

spec:
  containers:
    - name: app
      image: nginx:stable
```

A multi-container Pod contains multiple containers that share the Pod's network and may share volumes.

Example:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: multi-container-pod

spec:
  containers:
    - name: web
      image: nginx:stable

    - name: sidecar
      image: busybox:1.36
      command:
        - sh
        - -c
        - "while true; do sleep 3600; done"
```

The two containers run within the same Pod and can communicate using `localhost`.

# 🗁 Multi-Container Pod Patterns

Multi-container Pods are useful when containers have tightly coupled responsibilities.

Common patterns include:

**Sidecar Pattern**

A sidecar provides supporting functionality for the primary application.

Examples:

* Log forwarding.
* Proxying.
* Metrics collection.
* Configuration synchronization.

**Ambassador Pattern**

An ambassador container acts as a communication proxy between the application and external services.

**Adapter Pattern**

An adapter transforms application output into a format expected by monitoring or integration systems.

```mermaid id="xw6zdp"
flowchart TB
    subgraph POD["Multi-Container Pod"]
        APP["Main Application"]
        SIDE["Sidecar"]
        AMB["Ambassador"]
        ADAPTER["Adapter"]

        APP <--> SIDE
        APP <--> AMB
        APP --> ADAPTER
    end
```

These are architectural patterns, not separate Kubernetes resource types.

# 🗁 Pod Networking

Every Pod receives its own IP address within the cluster network.

Containers inside the same Pod share a network namespace.

This means they share:

* Pod IP address.
* Network interfaces.
* Routing configuration.
* Port space.

Containers in the same Pod can communicate using `localhost`.

For example, if one container listens on port `8080`, another container in the same Pod can access it through:

```text
http://localhost:8080
```

Different Pods have different IP addresses, even when they run on the same node.

Inspect Pod IP addresses:

```bash
kubectl get pods -o wide
```

Display the IP of a specific Pod:

```bash
kubectl get pod nginx-pod \
  -o jsonpath='{.status.podIP}'
```

# 🗁 Pod Storage

Containers in a Pod have separate writable container filesystems by default.

Kubernetes volumes allow containers to share files and access persistent or ephemeral storage.

Example:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: shared-storage-pod

spec:
  containers:
    - name: writer
      image: busybox:1.36

      command:
        - sh
        - -c
        - "while true; do date >> /data/log.txt; sleep 5; done"

      volumeMounts:
        - name: shared-data
          mountPath: /data

    - name: reader
      image: busybox:1.36

      command:
        - sh
        - -c
        - "while true; do cat /data/log.txt; sleep 10; done"

      volumeMounts:
        - name: shared-data
          mountPath: /data

  volumes:
    - name: shared-data
      emptyDir: {}
```

Both containers access the same `emptyDir` volume.

The volume exists for the lifetime of the Pod and is deleted when the Pod is removed.

For data that must survive Pod replacement, use an appropriate persistent storage solution.

# 🗁 Pod Lifecycle

A Pod has a lifecycle managed by Kubernetes.

Important Pod phases include:

| Phase | Description |
|---|---|
| Pending | Pod has been accepted but one or more containers have not been started |
| Running | Pod has been bound to a node and at least one container is running or starting |
| Succeeded | All containers completed successfully and will not be restarted |
| Failed | All containers have terminated and at least one failed |
| Unknown | Pod state cannot be determined |

A simplified lifecycle:

```mermaid id="v9e8az"
stateDiagram-v2
    [*] --> Pending
    Pending --> Running
    Pending --> Failed
    Running --> Succeeded
    Running --> Failed
    Running --> Unknown
    Unknown --> Running
    Unknown --> Failed
    Succeeded --> [*]
    Failed --> [*]
```

These phases describe the overall Pod state. Individual containers have their own states and restart behavior.

# 🗁 Pod Conditions

Pod conditions provide additional information about readiness and scheduling.

Common conditions include:

| Condition | Meaning |
|---|---|
| PodScheduled | Pod has been assigned to a node |
| PodReadyToStartContainers | Pod sandbox and networking are ready, where supported |
| Initialized | Init containers have completed successfully |
| ContainersReady | All containers are ready |
| Ready | Pod is ready to serve requests |

Inspect Pod conditions:

```bash
kubectl describe pod nginx-pod
```

View conditions using JSONPath:

```bash
kubectl get pod nginx-pod \
  -o jsonpath='{range .status.conditions[*]}{.type}={.status}{"\n"}{end}'
```

A Pod in the `Running` phase is not necessarily ready to receive application traffic.

# 🗁 Container States Inside a Pod

Each container in a Pod can have one of three primary states.

**Waiting**

The container is waiting for an operation before starting.

Possible reasons include:

* Image download.
* Image pull failure.
* Configuration problems.
* Container initialization.

**Running**

The container is executing.

**Terminated**

The container has stopped.

It may have exited successfully or failed with a non-zero exit code.

Inspect container states:

```bash
kubectl describe pod nginx-pod
```

Display container state information:

```bash
kubectl get pod nginx-pod -o json
```

# 🗁 Pod Restart Policy

A Pod can specify a restart policy that determines how its containers are restarted after termination.

Supported values:

| Policy | Behavior |
|---|---|
| Always | Restart containers whenever they terminate |
| OnFailure | Restart containers when they terminate unsuccessfully |
| Never | Do not restart terminated containers |

Example:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: restart-example

spec:
  restartPolicy: OnFailure

  containers:
    - name: worker
      image: busybox:1.36

      command:
        - sh
        - -c
        - "exit 1"
```

The restart policy applies to containers within the Pod.

For standalone Pods, the policy controls their container restart behavior. Higher-level controllers may create replacement Pods when a Pod fails or is deleted.

# 🗁 Init Containers

Init containers run before the application containers in a Pod start.

They are useful for preparation tasks such as:

* Checking dependencies.
* Preparing configuration.
* Downloading required data.
* Waiting for external services.
* Initializing shared directories.

Example:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: init-container-pod

spec:
  initContainers:
    - name: initialization
      image: busybox:1.36

      command:
        - sh
        - -c
        - "echo Initializing application"

  containers:
    - name: nginx
      image: nginx:stable
```

The application container starts only after the regular init containers have completed successfully.

Init containers execute sequentially.

# 🗁 Pod Resource Requests and Limits

Kubernetes allows resource requirements to be configured for each container.

The most common resources are:

* CPU.
* Memory.
* Ephemeral storage.

**Requests**

Requests define the resources used by the scheduler when selecting a suitable node.

**Limits**

Limits define resource consumption boundaries enforced at runtime.

Example:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: resource-pod

spec:
  containers:
    - name: nginx
      image: nginx:stable

      resources:
        requests:
          cpu: "250m"
          memory: "256Mi"

        limits:
          cpu: "500m"
          memory: "512Mi"
```

CPU is a compressible resource. Containers exceeding their CPU limits may be throttled.

Memory is generally non-compressible. Containers exceeding their memory limits may be terminated due to an out-of-memory condition.

# 🗁 Pod Health Probes

Kubernetes supports health probes to monitor application containers.

Three important probe types are:

**Liveness Probe**

Determines whether a container should be restarted because it is unhealthy.

**Readiness Probe**

Determines whether a container is ready to receive traffic.

**Startup Probe**

Determines whether an application has completed its startup process.

Example:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: health-check-pod

spec:
  containers:
    - name: nginx
      image: nginx:stable

      ports:
        - containerPort: 80

      startupProbe:
        httpGet:
          path: /
          port: 80
        failureThreshold: 30
        periodSeconds: 10

      livenessProbe:
        httpGet:
          path: /
          port: 80
        periodSeconds: 10

      readinessProbe:
        httpGet:
          path: /
          port: 80
        periodSeconds: 5
```

These probes help Kubernetes distinguish between a running process, a healthy application, and an application ready to receive traffic.

# 🗁 Pod Environment Variables

Environment variables provide configuration values to containers.

Example:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: environment-pod

spec:
  containers:
    - name: app
      image: nginx:stable

      env:
        - name: APP_ENV
          value: production

        - name: APP_PORT
          value: "8080"
```

Environment variables can also reference ConfigMaps and Secrets.

Example using a ConfigMap:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: config-pod

spec:
  containers:
    - name: app
      image: nginx:stable

      envFrom:
        - configMapRef:
            name: app-config
```

ConfigMaps and Secrets provide more maintainable configuration management than hardcoding application settings into container images.

# 🗁 Pod Security Context

A security context defines security-related settings for a Pod or its containers.

It can configure:

* User ID.
* Group ID.
* Filesystem group.
* Privilege escalation.
* Linux capabilities.
* Filesystem access restrictions.

Example:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: secure-pod

spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    runAsGroup: 3000
    fsGroup: 2000

  containers:
    - name: nginx
      image: nginxinc/nginx-unprivileged:stable

      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
```

The selected image and application must support the configured user, permissions, and filesystem restrictions.

# 🗁 Pod Scheduling

The Kubernetes Scheduler assigns Pods to suitable nodes.

A Pod may remain in the `Pending` phase when no node satisfies its scheduling requirements.

Scheduling decisions can consider:

* CPU and memory requests.
* Node selectors.
* Node affinity.
* Pod affinity and anti-affinity.
* Taints and tolerations.
* Persistent volume requirements.
* Topology constraints.

Example using a node selector:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: scheduled-pod

spec:
  nodeSelector:
    kubernetes.io/os: linux

  containers:
    - name: nginx
      image: nginx:stable
```

The Pod requires a Linux node, subject to other scheduling constraints.

# 🗁 Pod Labels and Selectors

Labels identify and organize Pods.

Selectors allow other Kubernetes resources to identify matching Pods.

Example:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: labeled-pod

  labels:
    app: frontend
    environment: production

spec:
  containers:
    - name: nginx
      image: nginx:stable
```

List Pods using a selector:

```bash
kubectl get pods -l app=frontend
```

A Service can use the same label to identify its backend Pods.

# 🗁 Pod Networking and DNS

Kubernetes provides DNS-based service discovery for workloads.

Pods can communicate using their IP addresses, while Services provide stable virtual network endpoints.

A Pod can access a Service by its DNS name.

For example:

```text
backend-service
```

Within the same namespace, this short name can resolve to the corresponding Service.

A fully qualified Service DNS name commonly follows this structure:

```text
<service-name>.<namespace>.svc.cluster.local
```

Example:

```text
backend-service.production.svc.cluster.local
```

The actual cluster domain may differ from `cluster.local`.

# 🗁 Ephemeral and Persistent Pods

Pods are generally treated as disposable workload instances.

A Pod may be terminated and replaced because of:

* Node failure.
* Deployment updates.
* Scaling operations.
* Eviction.
* Manual deletion.
* Application failure.

A replacement Pod is a new resource instance with a new UID and potentially a different IP address.

Persistent application data should therefore not depend solely on the container's writable filesystem or a Pod's temporary storage.

Use persistent volumes when data must survive Pod replacement.

# 🗁 Static Pods

Static Pods are managed directly by the kubelet rather than through the normal API-based workload controllers.

The kubelet monitors configured static Pod manifests and ensures that the corresponding Pods are running.

Static Pods are commonly used by kubeadm to run control plane components.

A typical manifest directory in kubeadm installations is:

```text
/etc/kubernetes/manifests/
```

Inspect static Pod manifests on a control plane node:

```bash
sudo ls -l /etc/kubernetes/manifests/
```

The exact directory depends on the kubelet configuration and Kubernetes distribution.

# 🗁 Pod Troubleshooting

Pod problems can originate from scheduling, image retrieval, configuration, storage, networking, or application execution.

Common Pod statuses and problems include:

| Status or Problem | Possible Cause |
|---|---|
| Pending | Scheduling constraints or insufficient resources |
| ImagePullBackOff | Image retrieval failure |
| ErrImagePull | Invalid image reference or registry access problem |
| CrashLoopBackOff | Container repeatedly exits and restarts |
| CreateContainerConfigError | Invalid configuration or missing dependency |
| CreateContainerError | Container creation failure |
| ContainerCreating | Container setup is still in progress |
| OOMKilled | Container terminated after exceeding memory constraints |
| FailedScheduling | No suitable node is available |

**List Pods**

```bash
kubectl get pods -A -o wide
```

**Inspect a Pod**

```bash
kubectl describe pod <pod-name>
```

**View application logs**

```bash
kubectl logs <pod-name>
```

**View logs from the previous container instance**

```bash
kubectl logs <pod-name> --previous
```

**Inspect events**

```bash
kubectl get events -A --sort-by=.metadata.creationTimestamp
```

**Inspect resource usage**

```bash
kubectl top pods
```

The `kubectl top` command requires a functioning Metrics API, commonly provided by Metrics Server.

# 🗁 Pod Best Practices

* Prefer Deployments or other workload controllers for long-running applications.
* Use meaningful Pod names and labels.
* Define CPU and memory requests.
* Configure suitable resource limits.
* Use readiness, liveness, and startup probes appropriately.
* Use ConfigMaps for non-sensitive configuration.
* Use Secrets for sensitive configuration.
* Avoid running containers as root when unnecessary.
* Use persistent volumes for durable application data.
* Keep container images small and maintainable.
* Use multi-container Pods only when containers have tightly coupled responsibilities.
* Avoid depending on Pod IP addresses as permanent endpoints.
* Monitor Pod health and resource consumption.
* Use appropriate scheduling constraints for specialized workloads.

# 🗁 Practical Pod Exercise

Create and manage a Pod using kubectl.

**Step 1: Create a namespace**

```bash
kubectl create namespace pod-lab
```

**Step 2: Create a Pod manifest**

Save the following configuration as `nginx-pod.yaml`.

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: nginx-pod
  namespace: pod-lab

  labels:
    app: nginx
    environment: testing

spec:
  containers:
    - name: nginx
      image: nginx:stable

      ports:
        - containerPort: 80

      resources:
        requests:
          cpu: "100m"
          memory: "128Mi"

        limits:
          cpu: "250m"
          memory: "256Mi"

      readinessProbe:
        httpGet:
          path: /
          port: 80
        initialDelaySeconds: 5
        periodSeconds: 5

      livenessProbe:
        httpGet:
          path: /
          port: 80
        initialDelaySeconds: 10
        periodSeconds: 10
```

**Step 3: Apply the manifest**

```bash
kubectl apply -f nginx-pod.yaml
```

**Step 4: Check Pod status**

```bash
kubectl get pods -n pod-lab -o wide
```

**Step 5: Inspect Pod details**

```bash
kubectl describe pod nginx-pod -n pod-lab
```

**Step 6: View application logs**

```bash
kubectl logs nginx-pod -n pod-lab
```

**Step 7: Inspect resource configuration**

```bash
kubectl get pod nginx-pod -n pod-lab -o yaml
```

**Step 8: Forward a local port**

```bash
kubectl port-forward pod/nginx-pod 8080:80 -n pod-lab
```

Open:

```text
http://localhost:8080
```

**Step 9: Delete the Pod**

```bash
kubectl delete pod nginx-pod -n pod-lab
```

**Step 10: Remove the namespace**

```bash
kubectl delete namespace pod-lab
```

# 🗁 Summary

A Pod is the smallest deployable unit in Kubernetes and provides the execution environment for one or more containers.

Important Pod concepts include:

* Pod architecture and container sharing.
* YAML configuration and metadata.
* Multi-container design patterns.
* Networking and storage.
* Lifecycle phases and conditions.
* Restart policies and init containers.
* Resource requests and limits.
* Health probes.
* Environment variables and security contexts.
* Scheduling and labels.
* Static Pods.
* Troubleshooting and operational best practices.

Pods form the foundation of Kubernetes workload management. Understanding their behavior makes it easier to work with Deployments, ReplicaSets, StatefulSets, DaemonSets, and other workload resources.
