# Kubernetes ReplicaSets

A ReplicaSet is a Kubernetes workload resource that maintains a stable number of running Pod replicas.

It continuously monitors the Pods matching its selector and creates or removes Pods to maintain the desired replica count.

ReplicaSets provide workload availability by ensuring that the specified number of Pod instances exists, even when individual Pods fail or are deleted.

Although ReplicaSets can be created directly, they are generally managed through Deployments, which provide additional capabilities such as rolling updates, revision history, and rollback.

# 🗁 What Is a ReplicaSet?

A ReplicaSet is a Kubernetes controller responsible for maintaining a desired number of identical Pods.

For example, if a ReplicaSet specifies three replicas, Kubernetes attempts to maintain three matching Pods.

If one Pod is deleted or fails, the ReplicaSet creates a replacement.

If the actual number of Pods exceeds the desired count, the ReplicaSet removes excess Pods.

Its primary responsibilities include:

* Maintaining the desired Pod replica count.
* Creating replacement Pods.
* Monitoring matching Pods.
* Scaling workloads.
* Managing Pod ownership.
* Supporting Deployment-based application management.

# 🗁 ReplicaSet Architecture

A ReplicaSet manages Pods using label selectors.

```mermaid
flowchart TB
    RS["ReplicaSet"]
    P1["Pod 1"]
    P2["Pod 2"]
    P3["Pod 3"]

    RS --> P1
    RS --> P2
    RS --> P3
```

The ReplicaSet controller continuously compares the desired replica count with the number of matching Pods.

```mermaid
flowchart TD
    A["Observe Matching Pods"] --> B["Compare Actual and Desired Replicas"]
    B --> C{"Replica Counts Match?"}
    C -->|Yes| D["Wait and Monitor"]
    C -->|No| E{"Actual Count Lower?"}
    E -->|Yes| F["Create Pods"]
    E -->|No| G["Remove Excess Pods"]
    F --> A
    G --> A
    D --> A
```

This reconciliation process helps maintain the desired workload state.

# 🗁 Creating a ReplicaSet

A ReplicaSet is defined using the `apps/v1` API.

Example:

```yaml
apiVersion: apps/v1
kind: ReplicaSet

metadata:
  name: nginx-replicaset

spec:
  replicas: 3

  selector:
    matchLabels:
      app: nginx

  template:
    metadata:
      labels:
        app: nginx

    spec:
      containers:
        - name: nginx
          image: nginx:stable

          ports:
            - containerPort: 80
```

Save the configuration as `replicaset.yaml`.

Create the ReplicaSet:

```bash
kubectl apply -f replicaset.yaml
```

Check the ReplicaSet:

```bash
kubectl get replicasets
```

Check the Pods:

```bash
kubectl get pods
```

Inspect its details:

```bash
kubectl describe replicaset nginx-replicaset
```

# 🗁 ReplicaSet YAML Structure

A ReplicaSet manifest contains several important fields.

| Field | Purpose |
|---|---|
| apiVersion | Defines the Kubernetes API version |
| kind | Specifies the resource type |
| metadata | Defines ReplicaSet identity and metadata |
| spec.replicas | Specifies the desired number of Pods |
| spec.selector | Identifies Pods managed by the ReplicaSet |
| spec.template | Defines the Pod template |
| spec.minReadySeconds | Defines how long a Pod must remain ready before being considered available |

The selector must match the labels defined in the Pod template.

For `apps/v1` ReplicaSets, the selector is required and immutable after creation.

# 🗁 Replica Count

The `replicas` field determines how many Pods the ReplicaSet should maintain.

Example:

```yaml
spec:
  replicas: 5
```

This configuration requests five matching Pods.

Check the replica count:

```bash
kubectl get replicaset nginx-replicaset
```

Example output:

```text
NAME              DESIRED   CURRENT   READY
nginx-replicaset  5         5         5
```

The actual replica count may temporarily differ from the desired count while Kubernetes reconciles the workload.

# 🗁 Scaling ReplicaSets

Scaling changes the desired number of Pods.

Scale a ReplicaSet to five replicas:

```bash
kubectl scale replicaset nginx-replicaset --replicas=5
```

Scale it down to two replicas:

```bash
kubectl scale replicaset nginx-replicaset --replicas=2
```

Verify the result:

```bash
kubectl get replicaset nginx-replicaset
```

Scaling can also be performed by editing the manifest:

```yaml
spec:
  replicas: 5
```

Apply the changes:

```bash
kubectl apply -f replicaset.yaml
```

The ReplicaSet controller creates or deletes Pods until the actual count matches the desired count.

# 🗁 ReplicaSet Labels and Selectors

ReplicaSets use label selectors to identify the Pods they manage.

Example:

```yaml
apiVersion: apps/v1
kind: ReplicaSet

metadata:
  name: backend-replicaset

spec:
  replicas: 3

  selector:
    matchLabels:
      app: backend
      tier: application

  template:
    metadata:
      labels:
        app: backend
        tier: application

    spec:
      containers:
        - name: backend
          image: nginx:stable
```

The selector matches Pods containing both labels:

```text
app=backend
tier=application
```

List matching Pods:

```bash
kubectl get pods -l app=backend
```

Inspect the ReplicaSet selector:

```bash
kubectl get replicaset backend-replicaset -o yaml
```

Selectors should be designed carefully. Overlapping selectors between controllers can cause unexpected ownership and workload behavior.

# 🗁 Pod Ownership

ReplicaSets manage Pods through Kubernetes owner references.

When a ReplicaSet creates a Pod, Kubernetes records the ReplicaSet as its controller owner.

Inspect Pod ownership:

```bash
kubectl get pod <pod-name> -o yaml
```

Look for:

```yaml
metadata:
  ownerReferences:
    - apiVersion: apps/v1
      kind: ReplicaSet
      name: nginx-replicaset
      controller: true
```

Owner references help Kubernetes understand which controller manages a resource.

A Pod created independently does not automatically become owned by a ReplicaSet simply because its labels match.

However, an orphan Pod that matches a ReplicaSet's selector may be adopted by that ReplicaSet if it has no controlling owner and is otherwise eligible.

# 🗁 Automatic Pod Replacement

A ReplicaSet automatically creates replacement Pods when matching Pods disappear.

For example, if a ReplicaSet maintains three replicas and one Pod is deleted, it creates another Pod to restore the desired count.

Check the Pods:

```bash
kubectl get pods -o wide
```

Delete one matching Pod:

```bash
kubectl delete pod <pod-name>
```

Check the ReplicaSet again:

```bash
kubectl get replicaset nginx-replicaset
```

List the Pods:

```bash
kubectl get pods
```

The ReplicaSet controller detects the reduced count and creates a replacement.

The replacement Pod is a new resource instance with a different name and UID.

# 🗁 ReplicaSet and Deployment Relationship

A Deployment manages ReplicaSets, and ReplicaSets manage Pods.

The relationship is hierarchical:

```mermaid
flowchart TB
    D["Deployment"]
    RS1["Current ReplicaSet"]
    RS2["Previous ReplicaSet"]
    P1["Pod 1"]
    P2["Pod 2"]
    P3["Pod 3"]

    D --> RS1
    D --> RS2

    RS1 --> P1
    RS1 --> P2
    RS1 --> P3
```

A Deployment provides higher-level workload management.

| Feature | ReplicaSet | Deployment |
|---|---|---|
| Maintains Pod replicas | Yes | Through ReplicaSets |
| Pod replacement | Yes | Through ReplicaSets |
| Rolling updates | No built-in rollout management | Yes |
| Revision history | No Deployment revision management | Yes |
| Rollback | No built-in rollout rollback | Yes |
| Declarative scaling | Yes | Yes |
| Recommended for application deployment | Usually managed by a Deployment | Yes |

For most stateless applications, create a Deployment rather than managing a ReplicaSet directly.

# 🗁 Deployment Update Behavior

When a Deployment's Pod template changes, it creates a new ReplicaSet.

The old ReplicaSet is scaled down while the new ReplicaSet is scaled up according to the Deployment's update strategy.

Example:

```mermaid
flowchart TD
    D["Deployment"] --> OLD["Old ReplicaSet"]
    D --> NEW["New ReplicaSet"]

    OLD --> O1["Old Pod"]
    OLD --> O2["Old Pod"]

    NEW --> N1["New Pod"]
    NEW --> N2["New Pod"]
    NEW --> N3["New Pod"]
```

The Deployment controller manages the transition between ReplicaSets.

The old ReplicaSet may remain with zero replicas so that the Deployment can use its revision history for rollback.

# 🗁 ReplicaSet Pod Template

The Pod template defines how new Pods are created.

It contains the Pod metadata and specification.

Example:

```yaml
spec:
  replicas: 3

  selector:
    matchLabels:
      app: web

  template:
    metadata:
      labels:
        app: web

    spec:
      containers:
        - name: web
          image: nginx:stable

          ports:
            - containerPort: 80
```

The ReplicaSet uses this template whenever it needs to create a replacement Pod.

Changing the Pod template of a standalone ReplicaSet does not trigger a Deployment-style rolling update. Existing Pods are not automatically replaced merely because the template changes.

For controlled application updates, use a Deployment.

# 🗁 ReplicaSet Readiness

A ReplicaSet tracks the readiness and availability of its Pods.

Important status fields include:

| Field | Meaning |
|---|---|
| replicas | Current number of Pods managed by the ReplicaSet |
| fullyLabeledReplicas | Number of Pods matching the ReplicaSet's labels |
| readyReplicas | Number of Pods reporting readiness |
| availableReplicas | Number of Pods considered available |
| observedGeneration | Most recent ReplicaSet generation observed by the controller |

Inspect ReplicaSet status:

```bash
kubectl get replicaset nginx-replicaset -o yaml
```

A Pod can exist and be running without being ready.

Readiness probes help Kubernetes determine whether an application container is ready to serve traffic.

# 🗁 ReplicaSet Resource Configuration

Resource requests and limits are defined in the Pod template.

Example:

```yaml
apiVersion: apps/v1
kind: ReplicaSet

metadata:
  name: resource-replicaset

spec:
  replicas: 3

  selector:
    matchLabels:
      app: resource-app

  template:
    metadata:
      labels:
        app: resource-app

    spec:
      containers:
        - name: app
          image: nginx:stable

          resources:
            requests:
              cpu: "250m"
              memory: "256Mi"

            limits:
              cpu: "500m"
              memory: "512Mi"
```

Each Pod receives the configured resource requirements.

The scheduler uses requests when selecting suitable nodes, while limits constrain container resource consumption.

# 🗁 ReplicaSet Namespace

ReplicaSets are namespaced resources.

They manage Pods within the same namespace.

Create a ReplicaSet in a specific namespace:

```yaml
apiVersion: apps/v1
kind: ReplicaSet

metadata:
  name: frontend-replicaset
  namespace: production

spec:
  replicas: 3

  selector:
    matchLabels:
      app: frontend

  template:
    metadata:
      labels:
        app: frontend

    spec:
      containers:
        - name: frontend
          image: nginx:stable
```

List ReplicaSets in a namespace:

```bash
kubectl get replicasets -n production
```

List ReplicaSets across all namespaces:

```bash
kubectl get replicasets -A
```

A ReplicaSet cannot manage Pods belonging to another namespace.

# 🗁 ReplicaSet Management Commands

Common kubectl commands for ReplicaSet management:

| Command | Purpose |
|---|---|
| `kubectl get replicasets` | List ReplicaSets |
| `kubectl get rs` | Short form for listing ReplicaSets |
| `kubectl describe rs NAME` | Display ReplicaSet details |
| `kubectl apply -f FILE.yaml` | Apply a ReplicaSet manifest |
| `kubectl scale rs NAME --replicas=N` | Change desired replica count |
| `kubectl edit rs NAME` | Edit a ReplicaSet |
| `kubectl get rs -o wide` | Display ReplicaSet details |
| `kubectl get rs -o yaml` | Display ReplicaSet configuration |
| `kubectl delete rs NAME` | Delete a ReplicaSet |

Example:

```bash
kubectl get rs -A
```

Inspect one ReplicaSet:

```bash
kubectl describe rs nginx-replicaset
```

Display matching Pods:

```bash
kubectl get pods -l app=nginx
```

# 🗁 ReplicaSet Troubleshooting

ReplicaSet problems can originate from selectors, Pod configuration, resource constraints, scheduling, or application failures.

Common problems:

| Problem | Possible Cause |
|---|---|
| Desired replicas not reached | Pod creation or scheduling failure |
| Pods remain Pending | Insufficient resources or scheduling constraints |
| ImagePullBackOff | Image retrieval failure |
| CrashLoopBackOff | Application repeatedly exits |
| ReplicaSet creates unexpected Pods | Incorrect or overlapping selector |
| Pods are not ready | Application or readiness probe failure |
| ReplicaSet has no matching Pods | Selector does not match Pod labels |

**List ReplicaSets**

```bash
kubectl get replicasets
```

**Inspect a ReplicaSet**

```bash
kubectl describe rs nginx-replicaset
```

**Check matching Pods**

```bash
kubectl get pods -l app=nginx
```

**Inspect Pod details**

```bash
kubectl describe pod <pod-name>
```

**Check application logs**

```bash
kubectl logs <pod-name>
```

**Inspect namespace events**

```bash
kubectl get events --sort-by=.metadata.creationTimestamp
```

**Check ReplicaSet configuration**

```bash
kubectl get rs nginx-replicaset -o yaml
```

Pay particular attention to the selector, Pod template labels, container image, resource requests, and Pod events.

# 🗁 ReplicaSet Best Practices

* Prefer Deployments for managing stateless applications.
* Use ReplicaSets directly only when there is a specific reason.
* Define an explicit replica count.
* Use unique and meaningful labels.
* Ensure selectors match Pod template labels.
* Avoid overlapping controller selectors.
* Configure resource requests and limits.
* Define appropriate readiness and liveness probes.
* Use stable container image versions.
* Monitor desired, current, ready, and available replicas.
* Keep application data outside disposable Pod filesystems.
* Avoid manually modifying ReplicaSets managed by Deployments.
* Use Deployments for controlled updates and rollback.

# 🗁 Practical ReplicaSet Exercise

Create and manage a ReplicaSet using kubectl.

**Step 1: Create a namespace**

```bash
kubectl create namespace replicaset-lab
```

**Step 2: Create a ReplicaSet manifest**

Save the following configuration as `nginx-replicaset.yaml`.

```yaml
apiVersion: apps/v1
kind: ReplicaSet

metadata:
  name: nginx-replicaset
  namespace: replicaset-lab

  labels:
    app: nginx

spec:
  replicas: 3

  selector:
    matchLabels:
      app: nginx

  template:
    metadata:
      labels:
        app: nginx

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
            periodSeconds: 5
```

**Step 3: Create the ReplicaSet**

```bash
kubectl apply -f nginx-replicaset.yaml
```

**Step 4: Verify the ReplicaSet**

```bash
kubectl get rs -n replicaset-lab
```

**Step 5: Inspect the Pods**

```bash
kubectl get pods -n replicaset-lab -o wide
```

**Step 6: Describe the ReplicaSet**

```bash
kubectl describe rs nginx-replicaset -n replicaset-lab
```

**Step 7: Delete one Pod**

Find a Pod name:

```bash
kubectl get pods -n replicaset-lab
```

Delete one matching Pod:

```bash
kubectl delete pod <pod-name> -n replicaset-lab
```

Check whether the ReplicaSet creates a replacement:

```bash
kubectl get pods -n replicaset-lab
```

**Step 8: Scale the ReplicaSet**

```bash
kubectl scale rs nginx-replicaset \
  --replicas=5 \
  -n replicaset-lab
```

Verify:

```bash
kubectl get rs nginx-replicaset -n replicaset-lab
```

**Step 9: Scale it down**

```bash
kubectl scale rs nginx-replicaset \
  --replicas=2 \
  -n replicaset-lab
```

**Step 10: Inspect the final state**

```bash
kubectl get all -n replicaset-lab
```

**Step 11: Clean up**

```bash
kubectl delete namespace replicaset-lab
```

# 🗁 Summary

A ReplicaSet is a Kubernetes controller that maintains a desired number of matching Pod replicas.

Important ReplicaSet concepts include:

* ReplicaSet architecture.
* Replica count and scaling.
* Labels and selectors.
* Pod ownership and replacement.
* Pod templates.
* Readiness and availability.
* Deployment and ReplicaSet relationships.
* Resource configuration.
* Namespace management.
* Troubleshooting and operational best practices.

ReplicaSets provide the mechanism for maintaining Pod replicas, while Deployments add higher-level application rollout and revision management.
