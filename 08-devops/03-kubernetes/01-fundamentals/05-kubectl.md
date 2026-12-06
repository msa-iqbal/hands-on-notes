# kubectl

`kubectl` is the official command-line tool for interacting with Kubernetes clusters.

It allows administrators and developers to manage cluster resources, deploy applications, inspect workloads, troubleshoot problems, and automate operational tasks.

Through `kubectl`, users communicate with the Kubernetes API Server to perform operations on Kubernetes resources.

Understanding `kubectl` is essential for Kubernetes administration and day-to-day DevOps workflows.

# 🗁 What Is kubectl?

`kubectl` is a command-line interface (CLI) used to communicate with the Kubernetes API.

It supports operations such as:
sss
* Creating Kubernetes resources.
* Viewing resource information.
* Updating resource configurations.
* Deleting resources.
* Managing application deployments.
* Inspecting Pods and nodes.
* Viewing application logs.
* Executing commands inside containers.
* Troubleshooting cluster problems.

A typical command follows this structure:

```bash
kubectl [command] [TYPE] [NAME] [flags]
```

Example:

```bash
kubectl get pods -n default
```

This command retrieves Pods from the `default` namespace.

# 🗁 How kubectl Works

`kubectl` communicates with the Kubernetes API Server using HTTP-based API requests.

The connection and authentication information are normally obtained from a kubeconfig file.

```mermaid
flowchart TD
    USER["Administrator"]
    CLI["kubectl"]
    CONFIG["kubeconfig"]
    API["Kubernetes API Server"]
    AUTH["Authentication and Authorization"]
    RES["Kubernetes Resources"]
    STORE[("etcd")]

    USER --> CLI
    CLI --> CONFIG
    CLI --> API
    API --> AUTH
    AUTH --> RES
    RES --> STORE
```

The general workflow is:

1. The user executes a `kubectl` command.
2. kubectl loads the active cluster configuration.
3. It connects to the API Server.
4. The API Server authenticates and authorizes the request.
5. Kubernetes processes the requested operation.
6. The API Server returns the result.

For commands that modify resources, Kubernetes also performs admission checks and persists accepted changes.

# 🗁 Installing kubectl

`kubectl` can be installed on Linux, Windows, and macOS.

The client version should be compatible with the Kubernetes cluster version. Kubernetes supports kubectl within one minor version difference of the API Server.

Official installation documentation:

<https://kubernetes.io/docs/tasks/tools/>

# 🗁 Linux Installation

On Linux, download the kubectl binary from the official Kubernetes release distribution.

Download the latest stable release:

```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
```

Download its checksum:

```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl.sha256"
```

Verify the checksum:

```bash
echo "$(cat kubectl.sha256)  kubectl" | sha256sum --check
```

Install the binary:

```bash
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
```

Verify installation:

```bash
kubectl version --client
```

# 🗁 Windows Installation

On Windows, kubectl can be installed using the Windows package manager.

Using winget:

```powershell
winget install -e --id Kubernetes.kubectl
```

Alternatively, using Chocolatey:

```powershell
choco install kubernetes-cli
```

Verify installation:

```powershell
kubectl version --client
```

# 🗁 macOS Installation

Using Homebrew:

```bash
brew install kubectl
```

Verify installation:

```bash
kubectl version --client
```

# 🗁 kubectl Version Information

Display the installed client version:

```bash
kubectl version --client
```

Display client and server versions:

```bash
kubectl version
```

The server version is available only when kubectl can connect to a Kubernetes API Server.

Version compatibility matters because newer clients may use features that are not supported by older clusters.

# 🗁 kubeconfig

A kubeconfig file contains the information required for kubectl to connect to Kubernetes clusters.

It can define:

* Cluster endpoints.
* Certificate authority information.
* Authentication credentials.
* User identities.
* Contexts.
* Namespace preferences.

The default kubeconfig location is:

```text
~/.kube/config
```

On Windows:

```text
%USERPROFILE%\.kube\config
```

A simplified kubeconfig example:

```yaml
apiVersion: v1
kind: Config

clusters:
  - name: development
    cluster:
      server: https://192.168.1.100:6443
      certificate-authority: /path/to/ca.crt

users:
  - name: developer
    user:
      token: REPLACE_WITH_TOKEN

contexts:
  - name: development-context
    context:
      cluster: development
      user: developer
      namespace: development

current-context: development-context
```

This is an illustrative configuration. Actual authentication may use client certificates, tokens, external credential plugins, or other supported mechanisms.

# 🗁 Viewing kubeconfig

Display the current kubeconfig:

```bash
kubectl config view
```

Display the configuration for the active context:

```bash
kubectl config view --minify
```

Display the current context:

```bash
kubectl config current-context
```

List configured contexts:

```bash
kubectl config get-contexts
```

Display the current cluster:

```bash
kubectl config view --minify -o jsonpath='{.clusters[0].name}'
```

Avoid exposing kubeconfig credentials in terminal recordings, logs, screenshots, or shared repositories.

# 🗁 Kubernetes Contexts

A context defines the combination of:

* Cluster.
* User.
* Namespace.

Contexts allow administrators to work with multiple Kubernetes clusters using a single kubectl installation.

For example:

* Development cluster.
* Staging cluster.
* Production cluster.

List contexts:

```bash
kubectl config get-contexts
```

Switch to another context:

```bash
kubectl config use-context development-context
```

Display the active context:

```bash
kubectl config current-context
```

Inspect a specific context:

```bash
kubectl config get-contexts development-context
```

# 🗁 Working with Multiple kubeconfig Files

Administrators may maintain separate kubeconfig files for different clusters.

The `KUBECONFIG` environment variable allows kubectl to load multiple configuration files.

Linux:

```bash
export KUBECONFIG=~/.kube/config:~/.kube/staging-config
```

Windows PowerShell:

```powershell
$env:KUBECONFIG="$HOME\.kube\config;$HOME\.kube\staging-config"
```

Inspect the merged configuration:

```bash
kubectl config view
```

The configuration files are merged according to kubeconfig loading rules.

# 🗁 Basic kubectl Commands

The most frequently used kubectl commands include:

| Command | Purpose |
|---|---|
| `kubectl get` | Lists resources |
| `kubectl describe` | Displays detailed resource information |
| `kubectl create` | Creates resources |
| `kubectl apply` | Creates or updates resources declaratively |
| `kubectl delete` | Deletes resources |
| `kubectl edit` | Opens a resource for editing |
| `kubectl logs` | Displays container logs |
| `kubectl exec` | Executes commands inside containers |
| `kubectl explain` | Displays resource documentation |
| `kubectl version` | Displays client and server versions |

# 🗁 Getting Kubernetes Resources

The `get` command retrieves information about Kubernetes resources.

List Pods:

```bash
kubectl get pods
```

List Deployments:

```bash
kubectl get deployments
```

List Services:

```bash
kubectl get services
```

List Nodes:

```bash
kubectl get nodes
```

List Namespaces:

```bash
kubectl get namespaces
```

List all common resources in the current namespace:

```bash
kubectl get all
```

The `all` shortcut does not include every Kubernetes resource type. For example, Secrets and ConfigMaps must be queried separately.

# 🗁 Resource Output Formats

kubectl supports multiple output formats.

**Wide output**

```bash
kubectl get pods -o wide
```

Displays additional information such as node placement and Pod IP addresses.

**YAML output**

```bash
kubectl get pod nginx -o yaml
```

Displays the resource representation in YAML.

**JSON output**

```bash
kubectl get pod nginx -o json
```

Displays the resource representation in JSON.

**Custom columns**

```bash
kubectl get pods \
  -o custom-columns=NAME:.metadata.name,STATUS:.status.phase,NODE:.spec.nodeName
```

**Name-only output**

```bash
kubectl get pods -o name
```

These formats are useful for administration, automation, and troubleshooting.

# 🗁 Describing Kubernetes Resources

The `describe` command displays detailed information about a resource.

Example:

```bash
kubectl describe pod nginx
```

It provides information such as:

* Resource metadata.
* Labels and annotations.
* Container specifications.
* Current status.
* Node assignment.
* Conditions.
* Events.

Describe a node:

```bash
kubectl describe node worker-01
```

Describe a Deployment:

```bash
kubectl describe deployment nginx
```

The `describe` command is especially useful when investigating scheduling problems, image pull failures, and container startup issues.

# 🗁 Creating Resources

kubectl supports imperative resource creation.

Create a Pod:

```bash
kubectl run nginx --image=nginx:stable
```

Create a Deployment:

```bash
kubectl create deployment nginx --image=nginx:stable
```

Create a namespace:

```bash
kubectl create namespace development
```

Create a ConfigMap:

```bash
kubectl create configmap app-config \
  --from-literal=APP_ENV=development
```

Imperative commands are convenient for quick operations and learning.

For repeatable infrastructure and application deployments, declarative manifests are generally preferred.

# 🗁 Applying Configuration

The `apply` command creates or updates resources from configuration files.

Example manifest:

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

Apply the configuration:

```bash
kubectl apply -f pod.yaml
```

Apply all supported manifests in a directory:

```bash
kubectl apply -f ./kubernetes/
```

Apply a remote manifest:

```bash
kubectl apply -f https://example.com/manifests/app.yaml
```

Use trusted remote manifests and review their contents before applying them.

# 🗁 Deleting Resources

Delete a Pod:

```bash
kubectl delete pod nginx-pod
```

Delete a Deployment:

```bash
kubectl delete deployment nginx
```

Delete a resource using its manifest:

```bash
kubectl delete -f pod.yaml
```

Delete all Pods in the current namespace:

```bash
kubectl delete pods --all
```

Delete a namespace:

```bash
kubectl delete namespace development
```

Deleting a namespace also deletes the namespaced resources it contains.

# 🗁 Working with Namespaces

Namespaces provide logical isolation for Kubernetes resources within a cluster.

List namespaces:

```bash
kubectl get namespaces
```

Create a namespace:

```bash
kubectl create namespace testing
```

List Pods in a specific namespace:

```bash
kubectl get pods -n testing
```

List Pods across all namespaces:

```bash
kubectl get pods -A
```

Set a namespace for the current context:

```bash
kubectl config set-context --current --namespace=testing
```

Verify the active namespace:

```bash
kubectl config view --minify
```

# 🗁 Working with Pods

List Pods:

```bash
kubectl get pods
```

List Pods in all namespaces:

```bash
kubectl get pods -A
```

Watch Pod changes:

```bash
kubectl get pods -w
```

Display Pod details:

```bash
kubectl describe pod nginx
```

Display Pod IP addresses and assigned nodes:

```bash
kubectl get pods -o wide
```

List Pods with a particular label:

```bash
kubectl get pods -l app=nginx
```

# 🗁 Working with Deployments

Create a Deployment:

```bash
kubectl create deployment nginx --image=nginx:stable
```

List Deployments:

```bash
kubectl get deployments
```

Scale a Deployment:

```bash
kubectl scale deployment nginx --replicas=3
```

Update the container image:

```bash
kubectl set image deployment/nginx nginx=nginx:1.27
```

Inspect rollout status:

```bash
kubectl rollout status deployment/nginx
```

View rollout history:

```bash
kubectl rollout history deployment/nginx
```

Undo the latest rollout:

```bash
kubectl rollout undo deployment/nginx
```

# 🗁 Working with Logs

The `logs` command displays output from containers.

Display Pod logs:

```bash
kubectl logs nginx-pod
```

Follow logs continuously:

```bash
kubectl logs -f nginx-pod
```

Display logs from a specific container:

```bash
kubectl logs nginx-pod -c nginx
```

Display logs from the previous container instance:

```bash
kubectl logs nginx-pod --previous
```

Display logs from a Pod in another namespace:

```bash
kubectl logs nginx-pod -n production
```

For Pods containing multiple containers, specify the container name when necessary.

# 🗁 Executing Commands Inside Containers

The `exec` command executes a command inside a running container.

Open an interactive shell:

```bash
kubectl exec -it nginx-pod -- /bin/sh
```

Execute a single command:

```bash
kubectl exec nginx-pod -- ls /
```

Execute a command in a specific container:

```bash
kubectl exec -it nginx-pod -c nginx -- /bin/sh
```

The `--` separator distinguishes kubectl options from the command passed to the container.

Not every container image includes a shell or debugging utilities.

# 🗁 Copying Files to and from Containers

The `cp` command copies files between the local filesystem and a container.

Copy a local file into a Pod:

```bash
kubectl cp ./config.json nginx-pod:/tmp/config.json
```

Copy a file from a Pod to the local machine:

```bash
kubectl cp nginx-pod:/tmp/output.log ./output.log
```

Specify a namespace:

```bash
kubectl cp ./config.json production/nginx-pod:/tmp/config.json
```

For multi-container Pods, specify the container when required:

```bash
kubectl cp ./config.json nginx-pod:/tmp/config.json -c nginx
```

The command relies on `tar` being available inside the container.

# 🗁 Port Forwarding

Port forwarding allows local applications to access a Kubernetes resource through a local network port.

Forward a local port to a Pod:

```bash
kubectl port-forward pod/nginx-pod 8080:80
```

Forward a local port to a Service:

```bash
kubectl port-forward service/nginx 8080:80
```

Access the application locally:

```text
http://localhost:8080
```

Port forwarding is useful for development, debugging, and testing internal applications without exposing them through an external Service.

# 🗁 Resource Editing

The `edit` command opens a resource configuration in a local editor.

Edit a Deployment:

```bash
kubectl edit deployment nginx
```

Edit a Service:

```bash
kubectl edit service nginx
```

The editor is determined by the configured environment and editor settings.

For repeatable infrastructure changes, updating the source manifest and applying it is generally preferable to manually editing live resources.

# 🗁 Resource Documentation with explain

The `explain` command displays documentation for Kubernetes API resources and their fields.

Display Pod documentation:

```bash
kubectl explain pods
```

Display Deployment documentation:

```bash
kubectl explain deployments
```

Inspect a nested field:

```bash
kubectl explain pods.spec.containers
```

Display recursive documentation:

```bash
kubectl explain pods --recursive
```

This command is useful when learning resource specifications without leaving the terminal.

# 🗁 Labels and Selectors

Labels are key-value pairs attached to Kubernetes objects.

Selectors allow users to retrieve resources based on their labels.

List Pods with a label:

```bash
kubectl get pods -l app=nginx
```

Match multiple labels:

```bash
kubectl get pods -l app=nginx,environment=production
```

Use set-based selection:

```bash
kubectl get pods -l 'environment in (production,staging)'
```

Display resource labels:

```bash
kubectl get pods --show-labels
```

Labels and selectors are commonly used by Deployments, Services, and automation tools to identify related resources.

# 🗁 Annotations

Annotations store additional metadata on Kubernetes resources.

Unlike labels, annotations are not intended primarily for selecting or grouping resources.

Add an annotation:

```bash
kubectl annotate pod nginx-pod \
  description="Web server Pod"
```

Display annotations:

```bash
kubectl get pod nginx-pod -o yaml
```

Update an existing annotation:

```bash
kubectl annotate pod nginx-pod \
  description="Updated web server Pod" --overwrite
```

Remove an annotation:

```bash
kubectl annotate pod nginx-pod description-
```

# 🗁 JSONPath Queries

JSONPath allows kubectl to extract specific information from Kubernetes resources.

Display Pod names:

```bash
kubectl get pods \
  -o jsonpath='{.items[*].metadata.name}'
```

Display node names:

```bash
kubectl get nodes \
  -o jsonpath='{.items[*].metadata.name}'
```

Display Pod IP addresses:

```bash
kubectl get pods \
  -o jsonpath='{.items[*].status.podIP}'
```

Display container images:

```bash
kubectl get pods \
  -o jsonpath='{.items[*].spec.containers[*].image}'
```

Display node and Pod information:

```bash
kubectl get pods \
  -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.nodeName}{"\n"}{end}'
```

JSONPath is useful for scripting and extracting structured Kubernetes information.

# 🗁 Watching Resource Changes

The `-w` or `--watch` option continuously displays resource changes.

Watch Pods:

```bash
kubectl get pods -w
```

Watch Deployments:

```bash
kubectl get deployments -w
```

Watch Nodes:

```bash
kubectl get nodes -w
```

Stop watching with `Ctrl+C`.

Watching resources is useful during deployments, scaling operations, and troubleshooting.

# 🗁 Kubernetes Events

Events provide information about significant changes and operations in a cluster.

List events:

```bash
kubectl get events
```

List events across all namespaces:

```bash
kubectl get events -A
```

Sort events by creation timestamp:

```bash
kubectl get events -A \
  --sort-by=.metadata.creationTimestamp
```

Events can help identify:

* Scheduling failures.
* Image pull failures.
* Container startup problems.
* Volume mounting errors.
* Node health changes.
* Failed resource operations.

Events have a limited retention period and should not be treated as permanent audit records.

# 🗁 kubectl Debugging Commands

Several kubectl commands are particularly useful for troubleshooting.

**Inspect a Pod**

```bash
kubectl describe pod <pod-name>
```

**View application logs**

```bash
kubectl logs <pod-name>
```

**View previous container logs**

```bash
kubectl logs <pod-name> --previous
```

**Execute a diagnostic command**

```bash
kubectl exec -it <pod-name> -- /bin/sh
```

**Inspect cluster nodes**

```bash
kubectl get nodes -o wide
```

**Inspect all system workloads**

```bash
kubectl get pods -n kube-system -o wide
```

**Inspect cluster events**

```bash
kubectl get events -A --sort-by=.metadata.creationTimestamp
```

# 🗁 Dry Run

A dry run allows users to validate or preview an operation without applying the resource changes to the cluster.

**Client-side dry run**

```bash
kubectl apply -f deployment.yaml --dry-run=client
```

This performs client-side processing and validation without sending the resource for persistence.

**Server-side dry run**

```bash
kubectl apply -f deployment.yaml --dry-run=server
```

This sends the request to the API Server for server-side processing without persisting the changes.

Server-side dry runs can evaluate admission behavior and server-side validation more accurately.

**Generate YAML without creating a resource**

```bash
kubectl create deployment nginx \
  --image=nginx:stable \
  --dry-run=client -o yaml
```

Dry runs are useful when testing manifests and preparing changes safely.

# 🗁 Resource Diff

The `diff` command compares the current live configuration with the configuration that would be applied from a manifest.

```bash
kubectl diff -f deployment.yaml
```

It helps identify changes before updating a resource.

The command may return a non-zero exit code when differences are detected. This does not necessarily indicate an execution failure.

# 🗁 Resource Management Across Files

kubectl supports applying multiple manifests from a directory.

Example directory:

```text
kubernetes/
├── namespace.yaml
├── deployment.yaml
├── service.yaml
└── configmap.yaml
```

Apply all manifests:

```bash
kubectl apply -f ./kubernetes/
```

Delete resources defined in the directory:

```bash
kubectl delete -f ./kubernetes/
```

Apply a specific file:

```bash
kubectl apply -f ./kubernetes/deployment.yaml
```

This workflow is useful for organizing application infrastructure as code.

# 🗁 kubectl Command Shortcuts

kubectl provides short names for many resource types.

| Resource | Full Name | Short Name |
|---|---|---|
| Pods | pods | po |
| Services | services | svc |
| Deployments | deployments | deploy |
| ReplicaSets | replicasets | rs |
| Nodes | nodes | no |
| Namespaces | namespaces | ns |
| PersistentVolumes | persistentvolumes | pv |
| PersistentVolumeClaims | persistentvolumeclaims | pvc |
| ConfigMaps | configmaps | cm |
| Secrets | secrets | secret |

Examples:

```bash
kubectl get po
kubectl get svc
kubectl get deploy
kubectl get rs
kubectl get ns
```

List supported resource short names:

```bash
kubectl api-resources
```

# 🗁 Shell Autocompletion

Shell autocompletion makes kubectl commands faster to write and reduces typing errors.

**Bash**

```bash
source <(kubectl completion bash)
```

To enable completion permanently, add the command to the appropriate Bash configuration file.

**Zsh**

```bash
source <(kubectl completion zsh)
```

Add it to `~/.zshrc` to enable it in future sessions.

**PowerShell**

```powershell
kubectl completion powershell | Out-String | Invoke-Expression
```

Add the command to the PowerShell profile for persistent configuration.

# 🗁 kubectl Best Practices

* Verify the active context before modifying cluster resources.
* Use explicit namespaces when working with multiple environments.
* Prefer declarative manifests for repeatable deployments.
* Review manifests before applying them.
* Use dry runs to validate changes.
* Use `kubectl diff` before applying important updates.
* Avoid exposing kubeconfig credentials.
* Use least-privilege RBAC permissions.
* Use labels and selectors consistently.
* Monitor resource changes with watch commands.
* Use resource requests and limits in workload definitions.
* Avoid deleting production resources without reviewing the target.
* Keep kubectl versions compatible with the cluster.
* Use scripts carefully and handle command failures explicitly.

# 🗁 Practical kubectl Exercise

Use a development Kubernetes cluster to practice common kubectl operations.

**Step 1: Check the client version**

```bash
kubectl version --client
```

**Step 2: Inspect the active context**

```bash
kubectl config current-context
```

**Step 3: Inspect cluster nodes**

```bash
kubectl get nodes -o wide
```

**Step 4: Create a namespace**

```bash
kubectl create namespace kubectl-lab
```

**Step 5: Create a Deployment**

```bash
kubectl create deployment nginx \
  --image=nginx:stable \
  -n kubectl-lab
```

**Step 6: Inspect the Deployment**

```bash
kubectl get deployments -n kubectl-lab
```

**Step 7: Inspect Pods**

```bash
kubectl get pods -n kubectl-lab -o wide
```

**Step 8: Inspect Deployment details**

```bash
kubectl describe deployment nginx -n kubectl-lab
```

**Step 9: Scale the Deployment**

```bash
kubectl scale deployment nginx \
  --replicas=3 \
  -n kubectl-lab
```

**Step 10: Verify replica count**

```bash
kubectl get pods -n kubectl-lab
```

**Step 11: Inspect application logs**

```bash
kubectl logs deployment/nginx -n kubectl-lab
```

**Step 12: Expose the Deployment inside the cluster**

```bash
kubectl expose deployment nginx \
  --port=80 \
  --target-port=80 \
  --name=nginx-service \
  -n kubectl-lab
```

**Step 13: Inspect the Service**

```bash
kubectl get services -n kubectl-lab
```

**Step 14: Test through port forwarding**

```bash
kubectl port-forward service/nginx-service 8080:80 \
  -n kubectl-lab
```

Open:

```text
http://localhost:8080
```

**Step 15: Clean up the exercise**

```bash
kubectl delete namespace kubectl-lab
```

# 🗁 Summary

`kubectl` is the primary command-line interface for managing Kubernetes clusters.

It provides commands for resource management, configuration, deployment, monitoring, and troubleshooting.

Important concepts include:

* kubectl installation and version compatibility.
* kubeconfig and contexts.
* Resource inspection and management.
* Namespaces, labels, and annotations.
* Deployment and Pod operations.
* Logs and container execution.
* Port forwarding and file copying.
* JSONPath and output formatting.
* Dry runs and resource diffs.
* Shell autocompletion.

Mastering kubectl provides the practical foundation for administering Kubernetes clusters and operating containerized applications.
