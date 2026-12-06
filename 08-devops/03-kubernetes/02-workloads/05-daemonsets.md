# Kubernetes DaemonSets

A DaemonSet is a Kubernetes workload resource that ensures a copy of a specific Pod runs on every eligible node or on a selected subset of nodes.

DaemonSets are commonly used for node-level services such as log collection, monitoring agents, storage components, networking plugins, and security agents.

Unlike Deployments, which maintain a specified number of interchangeable Pod replicas, DaemonSets associate workload instances with eligible cluster nodes.

# 🗁 What Is a DaemonSet?

A DaemonSet is a Kubernetes controller responsible for maintaining one Pod on each eligible node.

When a new eligible node joins the cluster, the DaemonSet controller automatically creates the corresponding Pod.

When a node becomes ineligible or is removed, the associated Pod is no longer required.

Common use cases include:

* Log collection agents.
* Monitoring agents.
* Node-level security agents.
* Storage management agents.
* Network plugins.
* Node configuration services.
* Hardware monitoring tools.

Examples of software commonly deployed using DaemonSets include Fluent Bit, Prometheus Node Exporter, and node-level infrastructure agents.

# 🗁 DaemonSet Architecture

A DaemonSet manages a Pod instance on each eligible node.

```mermaid id="d4m8nx"
flowchart TB
    DS["DaemonSet"]

    DS --> N1["Worker Node 1"]
    DS --> N2["Worker Node 2"]
    DS --> N3["Worker Node 3"]

    N1 --> P1["Daemon Pod"]
    N2 --> P2["Daemon Pod"]
    N3 --> P3["Daemon Pod"]
```

If a new eligible worker node joins the cluster, the DaemonSet controller creates another Pod automatically.

```mermaid id="k7x3pa"
flowchart TD
    A["New Node Joins Cluster"] --> B["DaemonSet Controller Detects Node"]
    B --> C{"Node Eligible?"}
    C -->|Yes| D["Create Daemon Pod"]
    C -->|No| E["Skip Node"]
    D --> F["Pod Runs on Node"]
```

The controller continuously reconciles the desired DaemonSet state with the eligible nodes.

# 🗁 DaemonSet vs Deployment

Deployments and DaemonSets manage workloads differently.

| Feature | Deployment | DaemonSet |
|---|---|---|
| Primary purpose | Maintain application replicas | Run a Pod on eligible nodes |
| Replica configuration | Explicit replica count | Based on eligible nodes |
| Node placement | Scheduler selects suitable nodes | Ensures coverage of eligible nodes |
| New node behavior | No automatic additional replica solely because a node joined | Creates a Pod on the new eligible node |
| Common use cases | Web applications and APIs | Monitoring, logging, and node agents |
| Scaling | Adjust replica count | Changes as eligible node count changes |

Use a Deployment when an application requires a specific number of replicas.

Use a DaemonSet when a service must run on each eligible node.

# 🗁 Creating a DaemonSet

A DaemonSet is defined using the `apps/v1` API.

Example:

```yaml id="j8q3mv"
apiVersion: apps/v1
kind: DaemonSet

metadata:
  name: nginx-daemonset

spec:
  selector:
    matchLabels:
      app: nginx-daemon

  template:
    metadata:
      labels:
        app: nginx-daemon

    spec:
      containers:
        - name: nginx
          image: nginx:stable

          ports:
            - containerPort: 80
```

Save the configuration as `daemonset.yaml`.

Create the DaemonSet:

```bash id="w2n6fk"
kubectl apply -f daemonset.yaml
```

Check its status:

```bash id="c5v9rx"
kubectl get daemonsets
```

List its Pods:

```bash id="m7p3za"
kubectl get pods -o wide
```

Inspect the DaemonSet:

```bash id="q4x8nb"
kubectl describe daemonset nginx-daemonset
```

The number of Pods depends on the number of eligible nodes and the DaemonSet's scheduling configuration.

# 🗁 DaemonSet YAML Structure

Important DaemonSet fields include:

| Field | Purpose |
|---|---|
| apiVersion | Defines the Kubernetes API version |
| kind | Specifies DaemonSet |
| metadata | Defines resource identity and metadata |
| spec.selector | Identifies Pods managed by the DaemonSet |
| spec.template | Defines the Pod configuration |
| spec.updateStrategy | Controls update behavior |
| spec.minReadySeconds | Defines the minimum readiness duration |
| spec.revisionHistoryLimit | Controls retained ControllerRevisions |
| spec.template.spec.nodeSelector | Selects eligible nodes |
| spec.template.spec.affinity | Defines scheduling preferences and constraints |
| spec.template.spec.tolerations | Allows Pods to tolerate matching node taints |

The selector must match the labels defined in the Pod template.

For `apps/v1` DaemonSets, the selector is required and immutable after creation.

# 🗁 DaemonSet Node Selection

A DaemonSet can run on all eligible nodes or on a selected subset.

Node selection is useful when a service should only run on specific types of infrastructure.

For example, a monitoring agent may need to run only on Linux nodes.

Example:

```yaml id="z9k4pw"
apiVersion: apps/v1
kind: DaemonSet

metadata:
  name: linux-agent

spec:
  selector:
    matchLabels:
      app: linux-agent

  template:
    metadata:
      labels:
        app: linux-agent

    spec:
      nodeSelector:
        kubernetes.io/os: linux

      containers:
        - name: agent
          image: busybox:1.36

          command:
            - sh
            - -c
            - "while true; do sleep 3600; done"
```

The DaemonSet schedules Pods only on nodes matching the specified selector, subject to other scheduling constraints.

Inspect node labels:

```bash id="b3w7nf"
kubectl get nodes --show-labels
```

Add a custom label:

```bash id="n6x2mv"
kubectl label node worker-1 node-role=monitoring
```

Use that label in a DaemonSet:

```yaml id="f4j8qa"
nodeSelector:
  node-role: monitoring
```

# 🗁 Node Affinity

Node affinity provides more expressive node selection than a simple node selector.

It supports:

* Required node affinity.
* Preferred node affinity.

Example:

```yaml id="x7m3kc"
spec:
  template:
    spec:
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
              - matchExpressions:
                  - key: node-role
                    operator: In
                    values:
                      - monitoring
```

The DaemonSet Pod is restricted to nodes matching the required affinity.

Node affinity is useful when DaemonSet workloads must run on specific hardware, operating systems, or infrastructure groups.

# 🗁 DaemonSet Tolerations

Nodes can use taints to repel Pods that do not tolerate them.

DaemonSet Pods commonly need to run on specialized or restricted nodes.

Kubernetes automatically adds certain tolerations to DaemonSet Pods, including tolerations for some node conditions such as `not-ready` and `unreachable`.

Additional tolerations can be configured manually.

Example:

```yaml id="a5q9wd"
spec:
  template:
    spec:
      tolerations:
        - key: dedicated
          operator: Equal
          value: infrastructure
          effect: NoSchedule
```

This allows the Pod to tolerate the matching taint:

```bash id="v3k8mf"
kubectl taint nodes worker-1 \
  dedicated=infrastructure:NoSchedule
```

Tolerations allow scheduling despite matching taints; they do not guarantee placement on a particular node.

# 🗁 DaemonSet Scheduling

DaemonSets use Kubernetes scheduling mechanisms to place their Pods on eligible nodes.

The DaemonSet controller evaluates node eligibility and creates the required Pods.

Scheduling can consider:

* Node selectors.
* Node affinity.
* Pod affinity and anti-affinity.
* Taints and tolerations.
* Resource requests.
* Storage requirements.
* Node conditions.

A DaemonSet does not simply create one Pod for every node regardless of constraints.

The actual number of Pods depends on eligible nodes and scheduling conditions.

Inspect node placement:

```bash id="k2w6nv"
kubectl get pods -o wide
```

Inspect the DaemonSet:

```bash id="p8f4zx"
kubectl describe daemonset nginx-daemonset
```

# 🗁 DaemonSet Update Strategy

DaemonSets support two primary update strategies.

**RollingUpdate**

Gradually replaces existing DaemonSet Pods with updated versions.

This is the default strategy.

**OnDelete**

Updates existing Pods only after they are manually deleted.

Example:

```yaml id="u6m2ra"
spec:
  updateStrategy:
    type: RollingUpdate
```

The update strategy determines how changes to the Pod template are applied across eligible nodes.

# 🗁 Rolling Updates

RollingUpdate gradually replaces existing DaemonSet Pods.

Example:

```yaml id="g4x8qv"
spec:
  updateStrategy:
    type: RollingUpdate

    rollingUpdate:
      maxUnavailable: 1
      maxSurge: 0
```

**maxUnavailable**

Defines the maximum number of DaemonSet Pods that can be unavailable during an update.

**maxSurge**

Defines the maximum number of additional Pods that can be created above the desired number during an update.

The default `maxSurge` is zero.

A simplified update process:

```mermaid id="w8n2fk"
flowchart TD
    A["Old DaemonSet Pods Running"] --> B["Select Node for Update"]
    B --> C["Replace Pod"]
    C --> D["Wait for Updated Pod"]
    D --> E{"More Nodes?"}
    E -->|Yes| B
    E -->|No| F["Update Complete"]
```

A DaemonSet can also use `maxSurge` to create an updated Pod before removing the old one, subject to node capacity and Pod scheduling requirements.

# 🗁 OnDelete Update Strategy

The OnDelete strategy does not automatically replace existing Pods when the Pod template changes.

Example:

```yaml id="r5q9xm"
spec:
  updateStrategy:
    type: OnDelete
```

After updating the manifest, manually delete an existing Pod:

```bash id="c8m3nv"
kubectl delete pod <pod-name>
```

The DaemonSet controller creates a replacement Pod using the updated template.

This strategy provides manual control over when individual nodes receive the new workload version.

# 🗁 Updating DaemonSet Images

A DaemonSet can be updated by changing the container image.

Example:

```bash id="j3w7ka"
kubectl set image daemonset/nginx-daemonset \
  nginx=nginx:1.27
```

Check the rollout:

```bash id="v6n2pc"
kubectl rollout status daemonset/nginx-daemonset
```

Inspect the DaemonSet:

```bash id="z9m4xf"
kubectl describe daemonset nginx-daemonset
```

List its Pods:

```bash id="q5k8wd"
kubectl get pods -o wide
```

The DaemonSet controller updates Pods according to the configured update strategy.

# 🗁 DaemonSet Rollout History

DaemonSets maintain revision history through ControllerRevision objects.

Inspect rollout history:

```bash id="b7x3mq"
kubectl rollout history daemonset/nginx-daemonset
```

Inspect a particular revision:

```bash id="n4w8cz"
kubectl rollout history daemonset/nginx-daemonset --revision=2
```

Roll back to a previous revision:

```bash id="p2f6vk"
kubectl rollout undo daemonset/nginx-daemonset
```

Check the rollout:

```bash id="x5j9ra"
kubectl rollout status daemonset/nginx-daemonset
```

Rollback restores a previous Pod template. It does not reverse changes made outside the DaemonSet, such as modifications to external systems or host configuration.

# 🗁 DaemonSet Resource Configuration

DaemonSet Pods consume resources on every eligible node.

Resource requests and limits should therefore be selected carefully.

Example:

```yaml id="m8q2xf"
spec:
  template:
    spec:
      containers:
        - name: agent
          image: busybox:1.36

          command:
            - sh
            - -c
            - "while true; do sleep 3600; done"

          resources:
            requests:
              cpu: "50m"
              memory: "64Mi"

            limits:
              cpu: "200m"
              memory: "128Mi"
```

If a DaemonSet runs on ten nodes, its resource requests are distributed across those ten nodes.

For example, a request of `50m` CPU and `64Mi` memory per Pod represents approximately:

* `500m` CPU in aggregate.
* `640Mi` memory in aggregate.

Actual resource consumption depends on the workload.

# 🗁 DaemonSet Host Access

Node-level agents sometimes need access to host resources.

Kubernetes supports host-related configuration through fields such as:

* `hostPath` volumes.
* `hostNetwork`.
* `hostPID`.
* `hostIPC`.

Example using a hostPath volume:

```yaml id="t7m4nx"
apiVersion: apps/v1
kind: DaemonSet

metadata:
  name: log-agent

spec:
  selector:
    matchLabels:
      app: log-agent

  template:
    metadata:
      labels:
        app: log-agent

    spec:
      containers:
        - name: agent
          image: busybox:1.36

          command:
            - sh
            - -c
            - "while true; do sleep 3600; done"

          volumeMounts:
            - name: host-logs
              mountPath: /host/var/log
              readOnly: true

      volumes:
        - name: host-logs
          hostPath:
            path: /var/log
            type: Directory
```

This example mounts the node's `/var/log` directory into the container.

Host access should be restricted to the minimum required paths and permissions.

# 🗁 DaemonSet Networking

DaemonSet Pods normally use the standard Kubernetes Pod networking model.

Some node-level networking components require host networking.

Example:

```yaml id="c9v3ka"
spec:
  template:
    spec:
      hostNetwork: true

      containers:
        - name: network-agent
          image: busybox:1.36
```

With `hostNetwork: true`, the Pod uses the node's network namespace.

This can be useful for infrastructure agents that need direct access to node networking.

However, host networking introduces port conflicts and reduces network isolation.

# 🗁 DaemonSet Namespaces

DaemonSets are namespaced resources.

A DaemonSet manages its Pods within the namespace where it is created.

Create a DaemonSet in a specific namespace:

```yaml id="f6k2wb"
apiVersion: apps/v1
kind: DaemonSet

metadata:
  name: monitoring-agent
  namespace: monitoring

spec:
  selector:
    matchLabels:
      app: monitoring-agent

  template:
    metadata:
      labels:
        app: monitoring-agent

    spec:
      containers:
        - name: agent
          image: busybox:1.36

          command:
            - sh
            - -c
            - "while true; do sleep 3600; done"
```

List DaemonSets:

```bash id="a3n7xq"
kubectl get daemonsets -n monitoring
```

List DaemonSets across namespaces:

```bash id="r8m5vd"
kubectl get daemonsets -A
```

# 🗁 DaemonSet Management Commands

Common kubectl commands:

| Command | Purpose |
|---|---|
| `kubectl get daemonsets` | List DaemonSets |
| `kubectl get ds` | Short form for listing DaemonSets |
| `kubectl describe ds NAME` | Display DaemonSet details |
| `kubectl apply -f FILE.yaml` | Apply a DaemonSet manifest |
| `kubectl edit ds NAME` | Edit a DaemonSet |
| `kubectl set image ds/NAME CONTAINER=IMAGE` | Update a container image |
| `kubectl rollout status ds/NAME` | Check rollout progress |
| `kubectl rollout history ds/NAME` | Inspect revision history |
| `kubectl rollout undo ds/NAME` | Roll back an update |
| `kubectl get pods -o wide` | Inspect Pod placement |
| `kubectl delete ds NAME` | Delete a DaemonSet |

Example:

```bash id="w4j9cf"
kubectl get ds -A
```

Inspect a DaemonSet:

```bash id="q7m2zn"
kubectl describe ds monitoring-agent -n monitoring
```

# 🗁 DaemonSet Troubleshooting

DaemonSet problems can originate from node selection, scheduling constraints, resource limitations, image retrieval, or Pod configuration.

Common problems:

| Problem | Possible Cause |
|---|---|
| DaemonSet has fewer Pods than expected | Some nodes are not eligible |
| Pod remains Pending | Insufficient resources or scheduling constraints |
| ImagePullBackOff | Image retrieval failure |
| CrashLoopBackOff | Application repeatedly exits |
| Pod not scheduled on a tainted node | Missing toleration |
| DaemonSet update stalls | Updated Pods cannot become ready |
| HostPath mount failure | Invalid path or incompatible volume type |
| Port conflict | Host networking or host port collision |

**List DaemonSets**

```bash id="n5x8qa"
kubectl get daemonsets -A
```

**Inspect a DaemonSet**

```bash id="m3v7kw"
kubectl describe daemonset nginx-daemonset
```

**Inspect node placement**

```bash id="z6p2fd"
kubectl get pods -o wide
```

**Inspect node labels**

```bash id="c8w4mn"
kubectl get nodes --show-labels
```

**Inspect Pod details**

```bash id="f2q9vx"
kubectl describe pod <pod-name>
```

**Check application logs**

```bash id="a7m3kp"
kubectl logs <pod-name>
```

**Inspect namespace events**

```bash id="v9x5wc"
kubectl get events --sort-by=.metadata.creationTimestamp
```

When troubleshooting, compare the DaemonSet's eligible node count with the number of scheduled, ready, and available Pods.

# 🗁 DaemonSet Best Practices

* Use DaemonSets for node-level services.
* Prefer Deployments for ordinary application replicas.
* Configure node selectors or affinity when workloads require specific nodes.
* Add tolerations when agents must run on tainted nodes.
* Define appropriate CPU and memory requests.
* Set resource limits based on workload requirements.
* Use RollingUpdate for controlled agent updates.
* Test updates on a limited set of nodes when possible.
* Use OnDelete when manual rollout control is necessary.
* Restrict hostPath access to required directories.
* Avoid unnecessary host networking and elevated privileges.
* Use read-only host mounts when possible.
* Monitor DaemonSet availability across all eligible nodes.
* Use stable container image versions.
* Configure appropriate health probes.
* Review security permissions for node-level agents.

# 🗁 Practical DaemonSet Exercise

Create a DaemonSet that runs a simple agent on every eligible worker node.

**Step 1: Create a namespace**

```bash id="k4m8xf"
kubectl create namespace daemonset-lab
```

**Step 2: Create a DaemonSet manifest**

Save the following configuration as `agent-daemonset.yaml`.

```yaml id="b7q3nv"
apiVersion: apps/v1
kind: DaemonSet

metadata:
  name: node-agent
  namespace: daemonset-lab

  labels:
    app: node-agent

spec:
  selector:
    matchLabels:
      app: node-agent

  updateStrategy:
    type: RollingUpdate

    rollingUpdate:
      maxUnavailable: 1

  template:
    metadata:
      labels:
        app: node-agent

    spec:
      containers:
        - name: agent
          image: busybox:1.36

          command:
            - sh
            - -c
            - "while true; do echo Node agent running; sleep 30; done"

          resources:
            requests:
              cpu: "50m"
              memory: "64Mi"

            limits:
              cpu: "200m"
              memory: "128Mi"
```

**Step 3: Apply the manifest**

```bash id="p2v6km"
kubectl apply -f agent-daemonset.yaml
```

**Step 4: Inspect the DaemonSet**

```bash id="x9w3fa"
kubectl get daemonsets -n daemonset-lab
```

**Step 5: Inspect Pod placement**

```bash id="m5q8nd"
kubectl get pods -n daemonset-lab -o wide
```

Each eligible node should have a corresponding Pod.

**Step 6: Inspect node information**

```bash id="c7f2va"
kubectl get nodes
```

Compare the number of eligible nodes with the DaemonSet's desired and ready Pod counts.

**Step 7: Inspect logs**

```bash id="r4n9bx"
kubectl logs -l app=node-agent -n daemonset-lab
```

**Step 8: Update the container image**

```bash id="j8m3qd"
kubectl set image daemonset/node-agent \
  agent=busybox:1.37 \
  -n daemonset-lab
```

**Step 9: Monitor the rollout**

```bash id="w6p2zk"
kubectl rollout status daemonset/node-agent \
  -n daemonset-lab
```

**Step 10: Inspect the final state**

```bash id="f3x7mv"
kubectl get daemonsets,pods -n daemonset-lab -o wide
```

**Step 11: Clean up**

```bash id="q9k4wc"
kubectl delete namespace daemonset-lab
```

# 🗁 Summary

A DaemonSet is a Kubernetes workload resource that ensures a Pod runs on every eligible node or selected subset of nodes.

Important DaemonSet concepts include:

* DaemonSet architecture.
* Deployment and DaemonSet differences.
* Node selectors and affinity.
* Taints and tolerations.
* Pod scheduling.
* RollingUpdate and OnDelete strategies.
* Rollout history and rollback.
* Resource configuration.
* Host access and networking.
* Namespace management.
* Troubleshooting and operational best practices.

DaemonSets are essential for managing node-level infrastructure services consistently across Kubernetes clusters.
