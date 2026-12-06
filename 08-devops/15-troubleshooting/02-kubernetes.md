# Kubernetes Troubleshooting

Kubernetes troubleshooting is the process of diagnosing and resolving problems involving Kubernetes clusters, nodes, Pods, workloads, Services, networking, storage, and cluster resources.

Kubernetes manages containerized applications through distributed components. A problem in one component can affect several workloads or even an entire cluster.

Effective troubleshooting requires understanding Kubernetes architecture, examining resource states, collecting logs and events, and identifying the actual cause of failures.

# 🗁 Kubernetes Troubleshooting Objectives

The main objectives include:

* Identify cluster and application failures.
* Diagnose unhealthy or unavailable Pods.
* Resolve scheduling and resource problems.
* Investigate networking and DNS failures.
* Diagnose persistent storage issues.
* Restore application availability.
* Identify infrastructure and configuration problems.
* Prevent recurring incidents.
* Maintain cluster reliability and performance.

# 🗁 Kubernetes Troubleshooting Architecture

Kubernetes troubleshooting involves several interconnected components.

```mermaid id="q3w8na"
flowchart TD
    A[kubectl] --> B[Kubernetes API Server]
    B --> C[Control Plane]
    C --> D[Scheduler]
    C --> E[Controller Manager]
    B --> F[Worker Nodes]
    F --> G[Kubelet]
    G --> H[Container Runtime]
    H --> I[Pods]
    I --> J[Containers]
    I --> K[Application Services]
```

Important components:

* API Server: Receives and processes Kubernetes API requests.
* Scheduler: Assigns unscheduled Pods to suitable nodes.
* Controller Manager: Runs controllers that maintain desired cluster state.
* Kubelet: Manages Pods assigned to a worker node.
* Container Runtime: Runs containers through the Container Runtime Interface.
* Pods: Provide the execution environment for application containers.

Understanding these components helps narrow down where a failure originates.

# 🗁 Kubernetes Troubleshooting Workflow

Use a structured diagnostic process:

```mermaid id="h7p4mq"
flowchart TD
    A[Problem Detected] --> B[Check Cluster Status]
    B --> C[Inspect Nodes]
    C --> D[Inspect Pods and Workloads]
    D --> E[Review Events and Logs]
    E --> F[Check Services and Networking]
    F --> G[Check Storage and Resources]
    G --> H{Root Cause Identified?}
    H -->|No| I[Collect More Evidence]
    I --> E
    H -->|Yes| J[Apply Correction]
    J --> K[Verify Recovery]
    K --> L[Monitor and Document]
```

# 🗁 Essential kubectl Commands

`kubectl` is the primary command-line tool for interacting with Kubernetes clusters.

Check the client version:

```bash
kubectl version --client
```

Check cluster information:

```bash
kubectl cluster-info
```

List cluster nodes:

```bash
kubectl get nodes
```

List namespaces:

```bash
kubectl get namespaces
```

List Pods in the current namespace:

```bash
kubectl get pods
```

List all Pods across namespaces:

```bash
kubectl get pods -A
```

Display detailed resource information:

```bash
kubectl get pods -o wide
```

These commands provide an initial overview of cluster health.

# 🗁 Checking Kubernetes Cluster Health

Start by checking whether the Kubernetes API is accessible.

```bash
kubectl cluster-info
```

Check node status:

```bash
kubectl get nodes
```

Inspect node details:

```bash
kubectl describe nodes
```

Check important system Pods:

```bash
kubectl get pods -n kube-system
```

Check cluster events:

```bash
kubectl get events -A --sort-by=.metadata.creationTimestamp
```

**Common Problems**

* API Server unavailable.
* Worker nodes not ready.
* Control-plane component failures.
* Network plugin problems.
* Container runtime unavailable.
* Resource exhaustion.

If the API Server is unavailable, most ordinary `kubectl` operations cannot communicate with the cluster. In self-managed clusters, investigate the control-plane host and its component logs directly.

# 🗁 Node NotReady

**Symptoms**

A worker node displays:

```text
NAME       STATUS
worker-1   NotReady
```

Inspect node details:

```bash
kubectl describe node worker-1
```

Check node conditions:

```bash
kubectl get node worker-1 -o yaml
```

Inspect recent cluster events:

```bash
kubectl get events -A --sort-by=.metadata.creationTimestamp
```

On the affected Linux node, check kubelet:

```bash
sudo systemctl status kubelet
```

Inspect kubelet logs:

```bash
sudo journalctl -u kubelet -n 100 --no-pager
```

Check container runtime:

```bash
sudo systemctl status containerd
```

**Possible Causes**

* Kubelet is stopped or unhealthy.
* Container runtime is unavailable.
* Node has insufficient memory or disk space.
* Network connectivity to the control plane is broken.
* CNI plugin is malfunctioning.
* Node has expired or invalid credentials.
* Host operating-system problems.

Check host resources:

```bash
free -h
df -h
uptime
```

Resolve the underlying node problem and verify that its status returns to `Ready`.

# 🗁 Pod Pending

**Symptoms**

A Pod remains in:

```text
STATUS: Pending
```

Inspect the Pod:

```bash
kubectl describe pod my-pod
```

Check recent events:

```bash
kubectl get events --sort-by=.metadata.creationTimestamp
```

Check node resources:

```bash
kubectl describe nodes
```

**Common Causes**

* Insufficient CPU or memory.
* No suitable node matches scheduling constraints.
* Required node labels are missing.
* Node affinity rules cannot be satisfied.
* Taints prevent scheduling.
* PersistentVolumeClaim is unbound.
* Resource quota has been exceeded.

Example event:

```text
0/3 nodes are available:
3 Insufficient cpu.
```

This indicates that available CPU resources cannot satisfy the Pod's scheduling requirements.

Inspect Pod resource requests:

```bash
kubectl get pod my-pod -o yaml
```

Review scheduling constraints and available cluster capacity before modifying the workload.

# 🗁 Pod ImagePullBackOff

**Symptoms**

A Pod displays:

```text
STATUS: ImagePullBackOff
```

Another related state is:

```text
STATUS: ErrImagePull
```

Inspect the Pod:

```bash
kubectl describe pod my-pod
```

Inspect the container image:

```bash
kubectl get pod my-pod \
  -o jsonpath='{.spec.containers[*].image}'
```

**Possible Causes**

* Incorrect image name.
* Invalid image tag.
* Image does not exist.
* Private registry authentication failure.
* Registry unavailable.
* Network connectivity problems.
* Missing or incorrectly configured image pull secret.

Check image pull secrets:

```bash
kubectl get pod my-pod \
  -o jsonpath='{.spec.imagePullSecrets[*].name}'
```

Check available secrets:

```bash
kubectl get secrets
```

Create a registry authentication secret when required:

```bash
kubectl create secret docker-registry registry-secret \
  --docker-server=registry.example.com \
  --docker-username=USERNAME \
  --docker-password=PASSWORD
```

Reference it in the Pod specification:

```yaml
spec:
  imagePullSecrets:
    - name: registry-secret
```

Use a secure credential-management process rather than hardcoding registry credentials in manifests or shell history.

# 🗁 Pod CrashLoopBackOff

**Symptoms**

A Pod repeatedly starts and terminates.

```text
NAME       READY   STATUS
my-pod     0/1     CrashLoopBackOff
```

Inspect Pod details:

```bash
kubectl describe pod my-pod
```

Inspect current logs:

```bash
kubectl logs my-pod
```

Inspect logs from the previous container instance:

```bash
kubectl logs my-pod --previous
```

For a multi-container Pod:

```bash
kubectl logs my-pod -c application --previous
```

**Possible Causes**

* Application startup failure.
* Missing environment variables.
* Incorrect configuration.
* Database connection failure.
* Invalid startup command.
* Application process exits unexpectedly.
* Liveness probe repeatedly fails.
* Insufficient memory.

Inspect the container state:

```bash
kubectl get pod my-pod -o yaml
```

Look for termination reasons and exit codes.

For example, an `OOMKilled` termination indicates that the container was killed due to memory exhaustion.

Correct the underlying application, configuration, probe, or resource problem rather than relying on repeated restarts.

# 🗁 Pod CreateContainerConfigError

**Symptoms**

A Pod displays:

```text
STATUS: CreateContainerConfigError
```

Inspect the Pod:

```bash
kubectl describe pod my-pod
```

Inspect referenced ConfigMaps:

```bash
kubectl get configmaps
```

Inspect referenced Secrets:

```bash
kubectl get secrets
```

**Possible Causes**

* Referenced ConfigMap does not exist.
* Referenced Secret does not exist.
* Incorrect environment variable references.
* Invalid volume configuration.
* Missing required configuration keys.

Example problematic configuration:

```yaml
env:
  - name: DATABASE_URL
    valueFrom:
      secretKeyRef:
        name: database-secret
        key: DATABASE_URL
```

Verify that the Secret and referenced key exist:

```bash
kubectl describe secret database-secret
```

Kubernetes may report missing referenced resources or keys in Pod events.

# 🗁 Pod Running but Application Unavailable

**Symptoms**

A Pod displays `Running`, but the application does not respond.

Check readiness:

```bash
kubectl get pods
```

Inspect container logs:

```bash
kubectl logs my-pod
```

Inspect the Pod:

```bash
kubectl describe pod my-pod
```

Check listening ports from inside the container when diagnostic tools are available:

```bash
kubectl exec my-pod -- ss -tulpn
```

Alternatively, use a suitable diagnostic container.

**Possible Causes**

* Application process is unhealthy.
* Application listens on the wrong interface.
* Container port is incorrect.
* Readiness probe fails.
* Application dependency is unavailable.
* Service selector does not match Pod labels.
* Network policy blocks traffic.

A `Running` Pod only indicates that its containers are running. It does not guarantee that the application is ready to receive requests.

# 🗁 Deployment Not Updating

**Symptoms**

A Deployment does not create updated Pods after a change.

Inspect Deployment:

```bash
kubectl get deployments
```

Describe Deployment:

```bash
kubectl describe deployment my-app
```

Inspect ReplicaSets:

```bash
kubectl get replicasets
```

Inspect rollout status:

```bash
kubectl rollout status deployment/my-app
```

Inspect rollout history:

```bash
kubectl rollout history deployment/my-app
```

**Possible Causes**

* Invalid Pod template.
* Image pull failure.
* Insufficient cluster resources.
* Readiness probe failures.
* Scheduling constraints.
* Deployment strategy configuration.
* ReplicaSet unable to create Pods.

Inspect the latest ReplicaSet and its Pods to identify the actual failure.

# 🗁 Deployment Rollout Stuck

**Symptoms**

A Deployment remains in a progressing state or fails to complete its rollout.

Check rollout status:

```bash
kubectl rollout status deployment/my-app
```

Inspect Deployment conditions:

```bash
kubectl describe deployment my-app
```

Check Pods:

```bash
kubectl get pods -l app=my-app
```

Inspect ReplicaSets:

```bash
kubectl get rs -l app=my-app
```

**Possible Causes**

* New Pods cannot become ready.
* Image cannot be pulled.
* Application startup failures.
* Insufficient resources.
* Incorrect readiness probes.
* Availability constraints prevent progress.

If the new release is faulty, roll back:

```bash
kubectl rollout undo deployment/my-app
```

Verify the rollback:

```bash
kubectl rollout status deployment/my-app
```

A rollback restores an earlier Deployment revision when available. It does not automatically reverse database migrations or external system changes.

# 🗁 Kubernetes Service Connectivity Problems

**Symptoms**

A Service exists, but clients cannot reach its backend Pods.

List Services:

```bash
kubectl get services
```

Inspect the Service:

```bash
kubectl describe service my-service
```

Check matching Pods:

```bash
kubectl get pods --show-labels
```

Inspect Service selectors:

```bash
kubectl get service my-service -o yaml
```

Inspect EndpointSlices:

```bash
kubectl get endpointslices
```

Inspect EndpointSlices for a specific Service:

```bash
kubectl get endpointslices \
  -l kubernetes.io/service-name=my-service
```

**Possible Causes**

* Service selector does not match Pod labels.
* No ready backend Pods exist.
* Incorrect `targetPort`.
* Application listens on a different port.
* Network policies block traffic.
* Cluster networking is malfunctioning.

Example Service:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  selector:
    app: my-app
  ports:
    - port: 80
      targetPort: 3000
  type: ClusterIP
```

The selector must match the labels of the intended Pods.

# 🗁 Kubernetes DNS Problems

**Symptoms**

Pods cannot resolve Service names.

Inspect CoreDNS Pods:

```bash
kubectl get pods -n kube-system \
  -l k8s-app=kube-dns
```

Inspect CoreDNS Service:

```bash
kubectl get service -n kube-system kube-dns
```

Inspect DNS configuration inside a Pod:

```bash
kubectl exec my-pod -- cat /etc/resolv.conf
```

Test DNS resolution using a diagnostic Pod:

```bash
kubectl run dns-test \
  --image=busybox:1.36 \
  --restart=Never \
  --rm -it \
  -- nslookup kubernetes.default
```

**Possible Causes**

* CoreDNS Pods are unavailable.
* DNS Service is misconfigured.
* Network plugin problems.
* Network policies block DNS traffic.
* Incorrect Service name.
* Incorrect namespace.
* DNS configuration is invalid.

For cross-namespace communication, use the Service's fully qualified DNS name:

```text
my-service.my-namespace.svc.cluster.local
```

# 🗁 Kubernetes Ingress Problems

**Symptoms**

An application works through a ClusterIP Service but is inaccessible through its Ingress hostname.

Inspect Ingress resources:

```bash
kubectl get ingress -A
```

Describe an Ingress:

```bash
kubectl describe ingress my-ingress
```

Check the Ingress controller:

```bash
kubectl get pods -A
```

Inspect controller logs using the correct namespace and controller Pod:

```bash
kubectl logs -n ingress-nginx \
  deployment/ingress-nginx-controller
```

**Possible Causes**

* Ingress controller is not running.
* Incorrect hostname.
* Incorrect backend Service.
* Incorrect backend port.
* Missing TLS Secret.
* DNS record points to the wrong address.
* Ingress class mismatch.
* Network or firewall restrictions.

Test hostname resolution:

```bash
nslookup app.example.com
```

Test the HTTP endpoint:

```bash
curl -v https://app.example.com
```

The controller implementation and supported Ingress behavior depend on the installed controller.

# 🗁 Kubernetes Network Policy Problems

**Symptoms**

Pods cannot communicate after NetworkPolicies are applied.

List policies:

```bash
kubectl get networkpolicies -A
```

Inspect a policy:

```bash
kubectl describe networkpolicy my-policy
```

Inspect Pod labels:

```bash
kubectl get pods --show-labels
```

**Possible Causes**

* Incorrect Pod selector.
* Missing ingress rules.
* Missing egress rules.
* Incorrect namespace selector.
* DNS traffic is blocked.
* Network plugin does not enforce NetworkPolicies.

NetworkPolicies are enforced by the cluster networking implementation. Creating a NetworkPolicy does not guarantee enforcement if the installed CNI plugin does not support it.

# 🗁 Kubernetes PersistentVolumeClaim Pending

**Symptoms**

A PersistentVolumeClaim remains:

```text
STATUS: Pending
```

Inspect PVCs:

```bash
kubectl get pvc
```

Describe a PVC:

```bash
kubectl describe pvc my-pvc
```

List PersistentVolumes:

```bash
kubectl get pv
```

List StorageClasses:

```bash
kubectl get storageclass
```

**Possible Causes**

* No matching PersistentVolume exists.
* StorageClass does not exist.
* Dynamic provisioning is unavailable.
* Requested capacity cannot be satisfied.
* Access modes do not match.
* Storage provisioner is failing.
* Volume topology constraints cannot be satisfied.

Inspect the PVC events to determine why provisioning or binding failed.

# 🗁 Kubernetes Volume Mount Problems

**Symptoms**

A Pod cannot start because a volume cannot be mounted.

Inspect the Pod:

```bash
kubectl describe pod my-pod
```

Inspect PVC status:

```bash
kubectl get pvc
```

Inspect PV details:

```bash
kubectl describe pv my-pv
```

**Possible Causes**

* PVC is not bound.
* Incorrect volume reference.
* Storage backend unavailable.
* Mount permissions are incorrect.
* Access mode conflicts.
* CSI driver failure.
* Node cannot access the storage system.

Check CSI components:

```bash
kubectl get pods -A
```

Identify the storage driver and inspect its controller and node plugin logs.

# 🗁 Kubernetes OOMKilled

**Symptoms**

A container terminates with:

```text
Reason: OOMKilled
```

Inspect Pod details:

```bash
kubectl describe pod my-pod
```

Inspect the last termination state:

```bash
kubectl get pod my-pod -o yaml
```

Check current resource usage:

```bash
kubectl top pods
```

Check node utilization:

```bash
kubectl top nodes
```

Example resource configuration:

```yaml
resources:
  requests:
    memory: "128Mi"
    cpu: "100m"
  limits:
    memory: "512Mi"
    cpu: "500m"
```

**Possible Causes**

* Application memory leak.
* Memory limit is too low.
* Large workload.
* Excessive concurrency.
* Unexpected memory consumption.
* Node-level memory pressure.

Increasing memory limits may resolve an undersized configuration, but application profiling is necessary when memory consumption grows unexpectedly.

# 🗁 Kubernetes CPU Throttling

**Symptoms**

Application response times increase even though Pods remain healthy.

Inspect resource usage:

```bash
kubectl top pods
```

Inspect resource configuration:

```bash
kubectl get pod my-pod -o yaml
```

Check node usage:

```bash
kubectl top nodes
```

**Possible Causes**

* CPU limits are too restrictive.
* Application has high CPU demand.
* Node is overloaded.
* Excessive request concurrency.
* Inefficient application code.

Review CPU requests and limits against actual workload requirements.

CPU limits are enforced through CPU scheduling controls and can cause throttling under sustained demand.

# 🗁 Kubernetes ResourceQuota Problems

**Symptoms**

Kubernetes rejects new resource creation with a quota-related error.

Inspect quotas:

```bash
kubectl get resourcequota
```

Describe a quota:

```bash
kubectl describe resourcequota my-quota
```

Inspect LimitRanges:

```bash
kubectl get limitrange
```

**Possible Causes**

* Namespace CPU quota exhausted.
* Namespace memory quota exhausted.
* Pod count limit reached.
* PVC storage quota exceeded.
* Object count limit reached.

Review current usage and the intended namespace capacity before changing quota settings.

# 🗁 Kubernetes ConfigMap Problems

**Symptoms**

Application configuration is missing or incorrect.

List ConfigMaps:

```bash
kubectl get configmaps
```

Inspect a ConfigMap:

```bash
kubectl describe configmap app-config
```

Display its YAML:

```bash
kubectl get configmap app-config -o yaml
```

**Possible Causes**

* ConfigMap does not exist.
* Incorrect key name.
* Wrong namespace.
* Incorrect volume mount.
* Application reads a different configuration path.

ConfigMap updates do not automatically restart Pods. Environment variables sourced from ConfigMaps are not updated inside existing processes. Mounted ConfigMap files can update eventually, but applications may need to reload their configuration.

# 🗁 Kubernetes Secret Problems

**Symptoms**

Application authentication or configuration fails because required credentials are missing or incorrect.

List Secrets:

```bash
kubectl get secrets
```

Inspect Secret metadata and keys:

```bash
kubectl describe secret app-secret
```

Decode a specific value for controlled debugging:

```bash
kubectl get secret app-secret \
  -o jsonpath='{.data.username}' | base64 --decode
```

**Possible Causes**

* Secret does not exist.
* Incorrect key name.
* Wrong namespace.
* Secret value is incorrect.
* Workload references the wrong Secret.
* External credential has expired.

Avoid exposing decoded secrets in terminal recordings, CI logs, or shared troubleshooting reports.

# 🗁 Kubernetes Liveness Probe Failures

**Symptoms**

Kubernetes repeatedly restarts a container because its liveness probe fails.

Inspect the Pod:

```bash
kubectl describe pod my-pod
```

Review recent events and container logs:

```bash
kubectl logs my-pod
```

Example liveness probe:

```yaml
livenessProbe:
  httpGet:
    path: /health
    port: 3000
  initialDelaySeconds: 10
  periodSeconds: 10
  timeoutSeconds: 5
  failureThreshold: 3
```

**Possible Causes**

* Incorrect health endpoint.
* Application is overloaded.
* Probe timeout is too short.
* Application requires more startup time.
* Health endpoint depends on an unavailable external service.

Use startup probes for slow-starting applications and design liveness checks to detect whether the application process is genuinely unable to recover.

# 🗁 Kubernetes Readiness Probe Failures

**Symptoms**

A Pod runs but does not receive traffic from a Service.

Inspect Pod status:

```bash
kubectl get pods
```

Describe the Pod:

```bash
kubectl describe pod my-pod
```

Inspect readiness configuration:

```bash
kubectl get pod my-pod -o yaml
```

**Possible Causes**

* Application is not ready.
* Readiness endpoint returns an error.
* Database connection is unavailable.
* Required initialization is incomplete.
* Probe settings are incorrect.

A failed readiness probe removes the Pod from the set of ready Service endpoints without necessarily restarting its containers.

# 🗁 Kubernetes Scheduling Problems

**Symptoms**

Pods remain pending because no node can satisfy their scheduling requirements.

Inspect Pod events:

```bash
kubectl describe pod my-pod
```

Inspect nodes and labels:

```bash
kubectl get nodes --show-labels
```

Inspect taints:

```bash
kubectl describe nodes
```

Inspect Pod scheduling constraints:

```bash
kubectl get pod my-pod -o yaml
```

**Possible Causes**

* Insufficient resources.
* Node selector mismatch.
* Required node affinity cannot be satisfied.
* Untolerated taints.
* Persistent storage constraints.
* Pod topology spread constraints.
* Maximum Pod capacity reached.

Correct the scheduling constraints or provide suitable node capacity rather than removing scheduling controls indiscriminately.

# 🗁 Kubernetes Control Plane Problems

**Symptoms**

The cluster becomes unavailable or control-plane operations fail.

Check API connectivity:

```bash
kubectl cluster-info
```

Inspect control-plane Pods in a self-managed cluster:

```bash
kubectl get pods -n kube-system
```

Inspect API Server and other component logs when accessible:

```bash
kubectl logs -n kube-system \
  kube-apiserver-control-plane
```

The exact Pod name depends on the cluster.

For kubeadm-based clusters, inspect static Pod manifests:

```bash
sudo ls -la /etc/kubernetes/manifests/
```

Inspect kubelet logs:

```bash
sudo journalctl -u kubelet -n 100 --no-pager
```

**Possible Causes**

* API Server failure.
* etcd unavailable.
* Control-plane resource exhaustion.
* Certificate expiration.
* Network connectivity failure.
* Invalid static Pod configuration.
* Disk or filesystem problems.

Managed Kubernetes platforms often restrict direct control-plane access. Use the provider's diagnostic tools and service status information where applicable.

# 🗁 Kubernetes etcd Problems

etcd stores Kubernetes cluster state and is a critical control-plane dependency.

Symptoms may include:

* API Server request failures.
* Slow cluster operations.
* Control-plane instability.
* Failed resource updates.
* etcd quorum or storage errors.

In a self-managed cluster, inspect etcd health using the configured endpoints and certificates:

```bash
ETCDCTL_API=3 etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/path/to/ca.crt \
  --cert=/path/to/healthcheck-client.crt \
  --key=/path/to/healthcheck-client.key \
  endpoint health
```

Inspect endpoint status:

```bash
ETCDCTL_API=3 etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/path/to/ca.crt \
  --cert=/path/to/healthcheck-client.crt \
  --key=/path/to/healthcheck-client.key \
  endpoint status --write-out=table
```

**Possible Causes**

* Insufficient disk capacity.
* Disk I/O latency.
* Network connectivity problems.
* Lost quorum.
* Certificate problems.
* Corrupted or unavailable data directories.

etcd recovery must follow a documented backup and restoration procedure. Avoid deleting etcd data or attempting arbitrary member reconfiguration.

# 🗁 Kubernetes Container Runtime Problems

**Symptoms**

Pods cannot start because the container runtime is unavailable.

On a worker node, inspect containerd:

```bash
sudo systemctl status containerd
```

Inspect runtime logs:

```bash
sudo journalctl -u containerd -n 100 --no-pager
```

Check node status:

```bash
kubectl describe node worker-1
```

Inspect runtime information:

```bash
sudo crictl info
```

List runtime containers:

```bash
sudo crictl ps -a
```

**Possible Causes**

* Container runtime stopped.
* Runtime configuration invalid.
* Disk space exhausted.
* Runtime socket unavailable.
* CRI integration failure.
* Container storage problems.

The runtime used by a cluster may differ. Use diagnostic commands appropriate to the installed runtime.

# 🗁 Kubernetes Events Troubleshooting

Events provide useful information about scheduling, container startup, health checks, and resource problems.

List events in the current namespace:

```bash
kubectl get events \
  --sort-by=.metadata.creationTimestamp
```

List events across namespaces:

```bash
kubectl get events -A \
  --sort-by=.metadata.creationTimestamp
```

Describe a specific Pod:

```bash
kubectl describe pod my-pod
```

Common event reasons include:

| Event | Meaning |
|---|---|
| `FailedScheduling` | Scheduler cannot assign the Pod |
| `FailedMount` | Volume mount operation failed |
| `FailedAttachVolume` | Volume attachment failed |
| `BackOff` | Repeated operation failures caused backoff |
| `Unhealthy` | Health probe failed |
| `FailedCreatePodSandBox` | Pod sandbox creation failed |
| `ImagePullBackOff` | Image retrieval repeatedly failed |

Events are valuable diagnostic evidence, but they have retention limits and should not be treated as a permanent audit log.

# 🗁 Kubernetes Debugging Commands

Inspect all important resources:

```bash
kubectl get all -A
```

Inspect a resource in YAML:

```bash
kubectl get pod my-pod -o yaml
```

Inspect resource details:

```bash
kubectl describe pod my-pod
```

Read container logs:

```bash
kubectl logs my-pod
```

Read previous container logs:

```bash
kubectl logs my-pod --previous
```

Execute a command inside a container:

```bash
kubectl exec -it my-pod -- sh
```

For a multi-container Pod:

```bash
kubectl exec -it my-pod -c application -- sh
```

Forward a local port to a Pod:

```bash
kubectl port-forward pod/my-pod 8080:3000
```

Forward a local port to a Service:

```bash
kubectl port-forward service/my-service 8080:80
```

Monitor resource usage:

```bash
kubectl top nodes
kubectl top pods -A
```

# 🗁 Kubernetes Debug Container

Sometimes the application image does not include debugging utilities such as `curl`, `nslookup`, or `tcpdump`.

An ephemeral debug container can provide diagnostic tools without modifying the application image.

Example:

```bash
kubectl debug -it pod/my-pod \
  --image=busybox:1.36 \
  --target=application
```

For a node-level diagnostic shell:

```bash
kubectl debug node/worker-1 -it \
  --image=ubuntu
```

The exact debugging capabilities depend on cluster configuration, permissions, and runtime support.

Debug containers should be removed or allowed to expire according to the cluster's operational policies.

# 🗁 Kubernetes Troubleshooting Scenario

**Scenario: An Application Is Unavailable**

Suppose a Deployment should expose an application through a Service.

Users report that the application is unavailable.

**Step 1: Check Deployment**

```bash
kubectl get deployments
```

Confirm that the expected replicas are available.

**Step 2: Check Pods**

```bash
kubectl get pods -l app=my-app
```

Identify Pods that are pending, restarting, or not ready.

**Step 3: Inspect Pod Details**

```bash
kubectl describe pod my-pod
```

Check events, readiness probes, scheduling, and container states.

**Step 4: Inspect Logs**

```bash
kubectl logs my-pod
```

If the container restarted:

```bash
kubectl logs my-pod --previous
```

**Step 5: Inspect Service**

```bash
kubectl describe service my-service
```

Check its selector and target port.

**Step 6: Inspect EndpointSlices**

```bash
kubectl get endpointslices \
  -l kubernetes.io/service-name=my-service
```

Confirm that ready backend endpoints exist.

**Step 7: Test Service Connectivity**

```bash
kubectl run network-test \
  --image=curlimages/curl \
  --restart=Never \
  --rm -it \
  -- curl -v http://my-service
```

**Step 8: Apply the Correction**

Correct the identified issue, such as a mismatched Service selector, invalid application port, or failed readiness probe.

**Step 9: Verify Recovery**

```bash
kubectl get pods
kubectl get services
kubectl get endpointslices
```

Test the application endpoint and monitor its health.

# 🗁 Kubernetes Troubleshooting Best Practices

* Start with cluster and node health.
* Inspect Pod status before changing resources.
* Use `kubectl describe` to understand events and conditions.
* Inspect current and previous container logs.
* Check Service selectors and EndpointSlices.
* Verify DNS and network connectivity.
* Inspect resource requests and limits.
* Review PersistentVolumeClaim and storage events.
* Validate health probes.
* Use debug containers when application images lack diagnostic tools.
* Avoid deleting critical resources during investigation.
* Preserve logs and events before recreating workloads.
* Follow controlled rollback and recovery procedures.
* Document incidents and root causes.

# 🗁 Practical Kubernetes Troubleshooting Checklist

* [ ] Kubernetes API is accessible.
* [ ] Control-plane components are healthy.
* [ ] Worker nodes are Ready.
* [ ] Kubelet and container runtime are operational.
* [ ] Pods are scheduled successfully.
* [ ] Images can be pulled.
* [ ] Containers start without repeated failures.
* [ ] Application logs have been reviewed.
* [ ] Resource usage is within expected limits.
* [ ] Services have ready endpoints.
* [ ] DNS resolution works.
* [ ] NetworkPolicies allow required traffic.
* [ ] Persistent volumes are mounted correctly.
* [ ] ConfigMaps and Secrets are available.
* [ ] Readiness and liveness probes behave correctly.
* [ ] Application functionality has been verified.

# 🗁 Key Takeaways

* Kubernetes troubleshooting requires understanding the cluster control plane, worker nodes, and application workloads.
* `kubectl get`, `kubectl describe`, `kubectl logs`, and `kubectl events` are essential diagnostic tools.
* `Pending` Pods commonly indicate scheduling or storage problems.
* `ImagePullBackOff` indicates that Kubernetes cannot retrieve the required image.
* `CrashLoopBackOff` indicates repeated container termination and restart attempts.
* `NotReady` nodes can result from kubelet, runtime, network, or resource problems.
* Service selectors and EndpointSlices help diagnose application connectivity.
* CoreDNS and CNI health are important for cluster networking.
* PersistentVolumeClaims and CSI drivers are essential for storage troubleshooting.
* Resource limits and health probes influence application availability.
* Rollbacks can restore previous application versions but do not reverse external state changes.
* Evidence-based troubleshooting and root cause analysis improve Kubernetes reliability.
