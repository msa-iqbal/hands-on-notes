# Kubernetes Commands Reference

Kubernetes (K8s) is a container orchestration platform for deploying, scaling, managing, and monitoring containerized applications across clusters.

This reference covers commonly used `kubectl` commands and Kubernetes operations involving clusters, nodes, namespaces, Pods, Deployments, ReplicaSets, StatefulSets, DaemonSets, Services, Ingress, ConfigMaps, Secrets, storage, security, troubleshooting, and Helm.

# 🗁 kubectl Command Structure

The general syntax of `kubectl` is:

```bash
kubectl [COMMAND] [TYPE] [NAME] [FLAGS]
```

Examples:

```bash
kubectl get pods
kubectl describe pod nginx
kubectl create deployment nginx --image=nginx
kubectl apply -f deployment.yaml
kubectl delete pod nginx
```

# 🗁 Installation and Version

### 🖆 Check kubectl Version

```bash
kubectl version
```

### 🖆 Display Client Version

```bash
kubectl version --client
```

### 🖆 Display Client Version as YAML

```bash
kubectl version --client -o yaml
```

### 🖆 Check Cluster Connectivity

```bash
kubectl cluster-info
```

### 🖆 Display Cluster API Endpoints

```bash
kubectl cluster-info dump
```

### 🖆 Check kubectl Configuration

```bash
kubectl config view
```

### 🖆 Check the Current Context

```bash
kubectl config current-context
```

### 🖆 Display kubectl Help

```bash
kubectl help
```

### 🖆 Get Help for a Specific Command

```bash
kubectl get --help
```

### 🖆 Display API Resources

```bash
kubectl api-resources
```

### 🖆 Display API Resources with Short Names

```bash
kubectl api-resources -o wide
```

### 🖆 Display API Versions

```bash
kubectl api-versions
```

### 🖆 Explain a Kubernetes Resource

```bash
kubectl explain pod
```

### 🖆 Explain a Resource Field

```bash
kubectl explain pod.spec.containers
```

### 🖆 Display Detailed Field Documentation

```bash
kubectl explain deployment.spec --recursive
```

# 🗁 Cluster Management

### 🖆 Display Cluster Information

```bash
kubectl cluster-info
```

### 🖆 List Nodes

```bash
kubectl get nodes
```

### 🖆 List Nodes with Additional Information

```bash
kubectl get nodes -o wide
```

### 🖆 Describe a Node

```bash
kubectl describe node <node-name>
```

### 🖆 Display Node Resource Usage

```bash
kubectl top nodes
```

### 🖆 Display Cluster Events

```bash
kubectl get events
```

### 🖆 Display Events Across All Namespaces

```bash
kubectl get events -A
```

### 🖆 Display Events Sorted by Timestamp

```bash
kubectl get events -A --sort-by=.metadata.creationTimestamp
```

### 🖆 Display Cluster Resources

```bash
kubectl get all -A
```

`kubectl get all` does not include every Kubernetes resource type. Use `kubectl api-resources` to discover available resource types.

### 🖆 Display Cluster Component Information

```bash
kubectl get componentstatuses
```

This legacy command is deprecated and is not supported by many modern Kubernetes clusters. Use cluster monitoring and control-plane health endpoints where available.

# 🗁 Context and Configuration Management

Kubernetes contexts allow `kubectl` to connect to different clusters using different credentials and namespaces.

### 🖆 Display Available Contexts

```bash
kubectl config get-contexts
```

### 🖆 Display the Current Context

```bash
kubectl config current-context
```

### 🖆 Switch to Another Context

```bash
kubectl config use-context <context-name>
```

### 🖆 Display Current Configuration

```bash
kubectl config view
```

### 🖆 Display Raw Configuration

```bash
kubectl config view --raw
```

Raw configuration may contain credentials and certificates. Avoid sharing its output.

### 🖆 Display Configuration for a Specific Context

```bash
kubectl config view --minify
```

### 🖆 Set a Default Namespace for the Current Context

```bash
kubectl config set-context --current --namespace=development
```

### 🖆 Set the Cluster for a Context

```bash
kubectl config set-context <context-name> --cluster=<cluster-name>
```

### 🖆 Set the User for a Context

```bash
kubectl config set-context <context-name> --user=<user-name>
```

### 🖆 Create a Context

```bash
kubectl config set-context development \
  --cluster=development-cluster \
  --user=developer \
  --namespace=development
```

### 🖆 Delete a Context

```bash
kubectl config delete-context <context-name>
```

### 🖆 Display Cluster Entries

```bash
kubectl config get-clusters
```

### 🖆 Display User Entries

```bash
kubectl config get-users
```

### 🖆 Use a Specific kubeconfig File

```bash
kubectl --kubeconfig=/path/to/config get nodes
```

### 🖆 Merge Configuration Files

```bash
KUBECONFIG=~/.kube/config:~/.kube/production-config kubectl config view --merge
```

# 🗁 Namespace Management

Namespaces logically separate Kubernetes resources within a cluster.

### 🖆 List Namespaces

```bash
kubectl get namespaces
```

### 🖆 List Namespaces with Short Name

```bash
kubectl get ns
```

### 🖆 Describe a Namespace

```bash
kubectl describe namespace <namespace>
```

### 🖆 Create a Namespace

```bash
kubectl create namespace development
```

### 🖆 Delete a Namespace

```bash
kubectl delete namespace development
```

### 🖆 List Pods in a Namespace

```bash
kubectl get pods -n development
```

### 🖆 List Resources Across All Namespaces

```bash
kubectl get pods -A
```

### 🖆 Set the Default Namespace

```bash
kubectl config set-context --current --namespace=development
```

### 🖆 Get Deployments from All Namespaces

```bash
kubectl get deployments -A
```

### 🖆 Get Services from All Namespaces

```bash
kubectl get services -A
```

# 🗁 Pod Management

Pods are the smallest deployable units in Kubernetes. A Pod can contain one or more containers that share network and storage resources.

### 🖆 List Pods

```bash
kubectl get pods
```

### 🖆 List Pods in All Namespaces

```bash
kubectl get pods -A
```

### 🖆 List Pods with Additional Information

```bash
kubectl get pods -o wide
```

### 🖆 Watch Pod Changes

```bash
kubectl get pods -w
```

### 🖆 Display Pod Names Only

```bash
kubectl get pods -o name
```

### 🖆 List Pods Using a Label Selector

```bash
kubectl get pods -l app=nginx
```

### 🖆 List Pods with Multiple Labels

```bash
kubectl get pods -l 'app=nginx,environment=production'
```

### 🖆 List Pods by Label Existence

```bash
kubectl get pods -l environment
```

### 🖆 List Pods by Label Exclusion

```bash
kubectl get pods -l 'environment!=production'
```

### 🖆 Describe a Pod

```bash
kubectl describe pod <pod-name>
```

### 🖆 Create a Pod Imperatively

```bash
kubectl run nginx --image=nginx
```

### 🖆 Create a Pod with a Specific Namespace

```bash
kubectl run nginx \
  --image=nginx \
  --namespace=development
```

### 🖆 Create a Pod with a Specific Port

```bash
kubectl run nginx \
  --image=nginx \
  --port=80
```

### 🖆 Create a Pod with Environment Variables

```bash
kubectl run app \
  --image=nginx \
  --env="APP_ENV=production"
```

### 🖆 Create a Pod with a Command

```bash
kubectl run test-pod \
  --image=busybox \
  --command -- sleep 3600
```

### 🖆 Create a Temporary Interactive Pod

```bash
kubectl run debug \
  --image=busybox \
  -it --rm \
  --restart=Never \
  -- sh
```

### 🖆 Delete a Pod

```bash
kubectl delete pod <pod-name>
```

### 🖆 Delete a Pod Gracefully with a Timeout

```bash
kubectl delete pod <pod-name> --grace-period=30
```

### 🖆 Force Delete a Pod

```bash
kubectl delete pod <pod-name> --force --grace-period=0
```

Force deletion removes the Pod object without waiting for confirmation that the workload has stopped on its node. Use it carefully, particularly for stateful workloads.

### 🖆 Delete All Pods in a Namespace

```bash
kubectl delete pods --all -n development
```

### 🖆 Delete Pods Using a Label Selector

```bash
kubectl delete pods -l app=nginx
```

### 🖆 Display Pod Logs

```bash
kubectl logs <pod-name>
```

### 🖆 Follow Pod Logs

```bash
kubectl logs -f <pod-name>
```

### 🖆 Display the Last 100 Log Lines

```bash
kubectl logs --tail=100 <pod-name>
```

### 🖆 Display Logs with Timestamps

```bash
kubectl logs --timestamps <pod-name>
```

### 🖆 Display Logs from the Previous Container Instance

```bash
kubectl logs <pod-name> --previous
```

### 🖆 Display Logs from a Specific Container

```bash
kubectl logs <pod-name> -c <container-name>
```

### 🖆 Follow Logs from a Specific Container

```bash
kubectl logs -f <pod-name> -c <container-name>
```

### 🖆 Display Logs from Pods Selected by Label

```bash
kubectl logs -l app=nginx --all-containers=true
```

### 🖆 Execute a Command Inside a Pod

```bash
kubectl exec <pod-name> -- ls /
```

### 🖆 Open an Interactive Shell

```bash
kubectl exec -it <pod-name> -- /bin/sh
```

### 🖆 Open Bash Inside a Pod

```bash
kubectl exec -it <pod-name> -- /bin/bash
```

### 🖆 Execute a Command in a Specific Container

```bash
kubectl exec -it <pod-name> -c <container-name> -- /bin/sh
```

### 🖆 Copy a File from Local Machine to a Pod

```bash
kubectl cp ./config.json <pod-name>:/app/config.json
```

### 🖆 Copy a File from a Pod to Local Machine

```bash
kubectl cp <pod-name>:/app/logs/app.log ./app.log
```

### 🖆 Copy Files from a Specific Container

```bash
kubectl cp ./config.json <pod-name>:/app/config.json -c <container-name>
```

`kubectl cp` relies on `tar` being available inside the container. For containers without `tar`, use an alternative file-transfer method.

# 🗁 Deployment Management

Deployments manage stateless application workloads and provide declarative updates, scaling, and rollback capabilities.

### 🖆 List Deployments

```bash
kubectl get deployments
```

### 🖆 List Deployments Across All Namespaces

```bash
kubectl get deployments -A
```

### 🖆 Display Deployment Details

```bash
kubectl get deployments -o wide
```

### 🖆 Describe a Deployment

```bash
kubectl describe deployment <deployment-name>
```

### 🖆 Create a Deployment

```bash
kubectl create deployment nginx --image=nginx
```

### 🖆 Create a Deployment with Replicas

```bash
kubectl create deployment nginx \
  --image=nginx \
  --replicas=3
```

### 🖆 Create a Deployment with a Specific Namespace

```bash
kubectl create deployment nginx \
  --image=nginx \
  -n development
```

### 🖆 Apply a Deployment Manifest

```bash
kubectl apply -f deployment.yaml
```

### 🖆 Update a Deployment Image

```bash
kubectl set image deployment/nginx nginx=nginx:1.27
```

### 🖆 Scale a Deployment

```bash
kubectl scale deployment nginx --replicas=5
```

### 🖆 Scale All Deployments Matching a Selector

```bash
kubectl scale deployment -l app=nginx --replicas=3
```

### 🖆 Enable Deployment Autoscaling

```bash
kubectl autoscale deployment nginx \
  --min=2 \
  --max=10 \
  --cpu-percent=70
```

### 🖆 Check Deployment Rollout Status

```bash
kubectl rollout status deployment/nginx
```

### 🖆 Display Deployment Rollout History

```bash
kubectl rollout history deployment/nginx
```

### 🖆 Display a Specific Revision

```bash
kubectl rollout history deployment/nginx --revision=2
```

### 🖆 Undo the Latest Deployment

```bash
kubectl rollout undo deployment/nginx
```

### 🖆 Roll Back to a Specific Revision

```bash
kubectl rollout undo deployment/nginx --to-revision=2
```

### 🖆 Restart a Deployment

```bash
kubectl rollout restart deployment/nginx
```

### 🖆 Pause a Deployment

```bash
kubectl rollout pause deployment/nginx
```

### 🖆 Resume a Deployment

```bash
kubectl rollout resume deployment/nginx
```

### 🖆 Delete a Deployment

```bash
kubectl delete deployment nginx
```

### 🖆 Edit a Deployment

```bash
kubectl edit deployment nginx
```

### 🖆 Replace a Deployment from a Manifest

```bash
kubectl replace -f deployment.yaml
```

# 🗁 ReplicaSet Management

ReplicaSets maintain a desired number of running Pod replicas.

### 🖆 List ReplicaSets

```bash
kubectl get replicasets
```

### 🖆 List ReplicaSets Across All Namespaces

```bash
kubectl get rs -A
```

### 🖆 Describe a ReplicaSet

```bash
kubectl describe replicaset <replicaset-name>
```

### 🖆 Create a ReplicaSet from a Manifest

```bash
kubectl apply -f replicaset.yaml
```

### 🖆 Scale a ReplicaSet

```bash
kubectl scale replicaset nginx-rs --replicas=4
```

### 🖆 Delete a ReplicaSet

```bash
kubectl delete replicaset nginx-rs
```

# 🗁 StatefulSet Management

StatefulSets manage stateful applications that require stable Pod identities and persistent storage associations.

### 🖆 List StatefulSets

```bash
kubectl get statefulsets
```

### 🖆 List StatefulSets Across All Namespaces

```bash
kubectl get statefulsets -A
```

### 🖆 Describe a StatefulSet

```bash
kubectl describe statefulset <statefulset-name>
```

### 🖆 Create a StatefulSet from a Manifest

```bash
kubectl apply -f statefulset.yaml
```

### 🖆 Scale a StatefulSet

```bash
kubectl scale statefulset database --replicas=3
```

### 🖆 Check StatefulSet Rollout Status

```bash
kubectl rollout status statefulset/database
```

### 🖆 Restart a StatefulSet

```bash
kubectl rollout restart statefulset/database
```

### 🖆 Delete a StatefulSet

```bash
kubectl delete statefulset database
```

Deleting a StatefulSet does not automatically delete its associated PersistentVolumes or PersistentVolumeClaims in every configuration. Check storage retention policies before removing stateful workloads.

# 🗁 DaemonSet Management

DaemonSets ensure that a copy of a Pod runs on selected nodes, commonly for logging agents, monitoring agents, and networking components.

### 🖆 List DaemonSets

```bash
kubectl get daemonsets
```

### 🖆 List DaemonSets Across All Namespaces

```bash
kubectl get daemonsets -A
```

### 🖆 Describe a DaemonSet

```bash
kubectl describe daemonset <daemonset-name>
```

### 🖆 Apply a DaemonSet Manifest

```bash
kubectl apply -f daemonset.yaml
```

### 🖆 Check DaemonSet Rollout Status

```bash
kubectl rollout status daemonset/<daemonset-name>
```

### 🖆 Restart a DaemonSet

```bash
kubectl rollout restart daemonset/<daemonset-name>
```

### 🖆 Delete a DaemonSet

```bash
kubectl delete daemonset <daemonset-name>
```

# 🗁 Jobs and CronJobs

Jobs manage tasks that run to completion. CronJobs schedule Jobs at recurring intervals.

### 🖆 List Jobs

```bash
kubectl get jobs
```

### 🖆 Describe a Job

```bash
kubectl describe job <job-name>
```

### 🖆 Create a Job

```bash
kubectl create job hello --image=busybox -- echo "Hello Kubernetes"
```

### 🖆 Create a Job from a Manifest

```bash
kubectl apply -f job.yaml
```

### 🖆 Display Job Logs

```bash
kubectl logs job/<job-name>
```

### 🖆 Delete a Job

```bash
kubectl delete job <job-name>
```

### 🖆 List CronJobs

```bash
kubectl get cronjobs
```

### 🖆 Describe a CronJob

```bash
kubectl describe cronjob <cronjob-name>
```

### 🖆 Create a CronJob

```bash
kubectl create cronjob hello \
  --image=busybox \
  --schedule="*/5 * * * *" \
  -- echo "Hello Kubernetes"
```

### 🖆 Create a Job from an Existing CronJob

```bash
kubectl create job manual-job --from=cronjob/hello
```

### 🖆 Suspend a CronJob

```bash
kubectl patch cronjob hello -p '{"spec":{"suspend":true}}'
```

### 🖆 Resume a CronJob

```bash
kubectl patch cronjob hello -p '{"spec":{"suspend":false}}'
```

### 🖆 Delete a CronJob

```bash
kubectl delete cronjob hello
```

# 🗁 Service Management

Services provide stable network endpoints for accessing Pods.

### 🖆 List Services

```bash
kubectl get services
```

### 🖆 List Services Across All Namespaces

```bash
kubectl get services -A
```

### 🖆 Describe a Service

```bash
kubectl describe service <service-name>
```

### 🖆 Create a ClusterIP Service

```bash
kubectl expose deployment nginx \
  --name=nginx-service \
  --port=80 \
  --target-port=80
```

### 🖆 Create a NodePort Service

```bash
kubectl expose deployment nginx \
  --name=nginx-nodeport \
  --type=NodePort \
  --port=80
```

### 🖆 Create a LoadBalancer Service

```bash
kubectl expose deployment nginx \
  --name=nginx-lb \
  --type=LoadBalancer \
  --port=80
```

### 🖆 Create a Service from a Manifest

```bash
kubectl apply -f service.yaml
```

### 🖆 Delete a Service

```bash
kubectl delete service nginx-service
```

### 🖆 Display Service Endpoints

```bash
kubectl get endpoints
```

### 🖆 Display EndpointSlices

```bash
kubectl get endpointslices
```

### 🖆 Describe EndpointSlices

```bash
kubectl describe endpointslice <endpoint-slice-name>
```

# 🗁 Port Forwarding

Port forwarding creates a temporary connection between a local port and a Kubernetes resource port.

### 🖆 Forward a Local Port to a Pod

```bash
kubectl port-forward pod/<pod-name> 8080:80
```

### 🖆 Forward a Local Port to a Deployment

```bash
kubectl port-forward deployment/nginx 8080:80
```

### 🖆 Forward a Local Port to a Service

```bash
kubectl port-forward service/nginx-service 8080:80
```

### 🖆 Forward Multiple Ports

```bash
kubectl port-forward pod/<pod-name> 8080:80 8443:443
```

### 🖆 Listen on All Local Interfaces

```bash
kubectl port-forward --address 0.0.0.0 service/nginx-service 8080:80
```

By default, port forwarding listens on localhost. Binding to all interfaces makes the forwarded service reachable through other network interfaces and should be used only when intended.

# 🗁 Ingress Management

Ingress exposes HTTP and HTTPS routes to Services through an Ingress controller.

### 🖆 List Ingress Resources

```bash
kubectl get ingress
```

### 🖆 List Ingress Resources Across All Namespaces

```bash
kubectl get ingress -A
```

### 🖆 Describe an Ingress

```bash
kubectl describe ingress <ingress-name>
```

### 🖆 Create an Ingress from a Manifest

```bash
kubectl apply -f ingress.yaml
```

### 🖆 Delete an Ingress

```bash
kubectl delete ingress <ingress-name>
```

### 🖆 List Ingress Classes

```bash
kubectl get ingressclass
```

### 🖆 Describe an Ingress Class

```bash
kubectl describe ingressclass <class-name>
```

# 🗁 ConfigMap Management

ConfigMaps store non-confidential configuration data for applications.

### 🖆 List ConfigMaps

```bash
kubectl get configmaps
```

### 🖆 Describe a ConfigMap

```bash
kubectl describe configmap <configmap-name>
```

### 🖆 Create a ConfigMap from Literal Values

```bash
kubectl create configmap app-config \
  --from-literal=APP_ENV=production \
  --from-literal=APP_PORT=3000
```

### 🖆 Create a ConfigMap from a File

```bash
kubectl create configmap app-config \
  --from-file=config.json
```

### 🖆 Create a ConfigMap from a Directory

```bash
kubectl create configmap app-config \
  --from-file=./config/
```

### 🖆 Create a ConfigMap from an Environment File

```bash
kubectl create configmap app-config \
  --from-env-file=.env
```

### 🖆 Display ConfigMap Data

```bash
kubectl get configmap app-config -o yaml
```

### 🖆 Edit a ConfigMap

```bash
kubectl edit configmap app-config
```

### 🖆 Delete a ConfigMap

```bash
kubectl delete configmap app-config
```

# 🗁 Secret Management

Secrets store sensitive configuration data such as passwords, tokens, and credentials.

### 🖆 List Secrets

```bash
kubectl get secrets
```

### 🖆 Describe a Secret

```bash
kubectl describe secret <secret-name>
```

### 🖆 Create a Secret from Literal Values

```bash
kubectl create secret generic db-secret \
  --from-literal=username=admin \
  --from-literal=password=change-me
```

### 🖆 Create a Secret from a File

```bash
kubectl create secret generic tls-secret \
  --from-file=certificate.crt \
  --from-file=private.key
```

### 🖆 Create a Docker Registry Secret

```bash
kubectl create secret docker-registry registry-secret \
  --docker-server=https://index.docker.io/v1/ \
  --docker-username=<username> \
  --docker-password=<password> \
  --docker-email=<email>
```

### 🖆 Create a TLS Secret

```bash
kubectl create secret tls app-tls \
  --cert=tls.crt \
  --key=tls.key
```

### 🖆 Display Secret Metadata

```bash
kubectl get secret db-secret -o yaml
```

Secret values are commonly base64-encoded in YAML output. Base64 is encoding, not encryption. Use encryption at rest, restrictive RBAC permissions, and an appropriate secret-management solution.

### 🖆 Delete a Secret

```bash
kubectl delete secret db-secret
```

# 🗁 Persistent Storage Management

### 🖆 List PersistentVolumes

```bash
kubectl get persistentvolumes
```

### 🖆 List PersistentVolumeClaims

```bash
kubectl get persistentvolumeclaims
```

### 🖆 Describe a PersistentVolume

```bash
kubectl describe pv <pv-name>
```

### 🖆 Describe a PersistentVolumeClaim

```bash
kubectl describe pvc <pvc-name>
```

### 🖆 Create a PersistentVolume from a Manifest

```bash
kubectl apply -f persistent-volume.yaml
```

### 🖆 Create a PersistentVolumeClaim from a Manifest

```bash
kubectl apply -f persistent-volume-claim.yaml
```

### 🖆 Delete a PersistentVolumeClaim

```bash
kubectl delete pvc <pvc-name>
```

### 🖆 Delete a PersistentVolume

```bash
kubectl delete pv <pv-name>
```

### 🖆 List StorageClasses

```bash
kubectl get storageclass
```

### 🖆 Describe a StorageClass

```bash
kubectl describe storageclass <storage-class-name>
```

### 🖆 Set a Default StorageClass

```bash
kubectl annotate storageclass <storage-class-name> \
  storageclass.kubernetes.io/is-default-class=true
```

# 🗁 Node Management and Scheduling

### 🖆 List Nodes

```bash
kubectl get nodes
```

### 🖆 Describe a Node

```bash
kubectl describe node <node-name>
```

### 🖆 Mark a Node as Unschedulable

```bash
kubectl cordon <node-name>
```

### 🖆 Mark a Node as Schedulable

```bash
kubectl uncordon <node-name>
```

### 🖆 Drain a Node

```bash
kubectl drain <node-name> --ignore-daemonsets
```

### 🖆 Drain a Node and Delete EmptyDir Data

```bash
kubectl drain <node-name> \
  --ignore-daemonsets \
  --delete-emptydir-data
```

### 🖆 Evict Pods Before Node Maintenance

```bash
kubectl drain <node-name> \
  --ignore-daemonsets \
  --grace-period=60
```

### 🖆 Add a Label to a Node

```bash
kubectl label node <node-name> environment=production
```

### 🖆 Update a Node Label

```bash
kubectl label node <node-name> environment=staging --overwrite
```

### 🖆 Remove a Node Label

```bash
kubectl label node <node-name> environment-
```

### 🖆 Add a Taint to a Node

```bash
kubectl taint nodes <node-name> dedicated=production:NoSchedule
```

### 🖆 Remove a Taint from a Node

```bash
kubectl taint nodes <node-name> dedicated=production:NoSchedule-
```

# 🗁 Resource Management and Limits

### 🖆 Display Resource Usage of Nodes

```bash
kubectl top nodes
```

### 🖆 Display Resource Usage of Pods

```bash
kubectl top pods
```

### 🖆 Display Pod Usage Across All Namespaces

```bash
kubectl top pods -A
```

### 🖆 Display Container-Level Resource Usage

```bash
kubectl top pods --containers
```

### 🖆 Sort Pods by CPU Usage

```bash
kubectl top pods --sort-by=cpu
```

### 🖆 Sort Pods by Memory Usage

```bash
kubectl top pods --sort-by=memory
```

### 🖆 Display Resource Quotas

```bash
kubectl get resourcequotas
```

### 🖆 Describe a ResourceQuota

```bash
kubectl describe resourcequota <quota-name>
```

### 🖆 Display LimitRanges

```bash
kubectl get limitranges
```

### 🖆 Describe a LimitRange

```bash
kubectl describe limitrange <limitrange-name>
```

# 🗁 Autoscaling Commands

### 🖆 Create a Horizontal Pod Autoscaler

```bash
kubectl autoscale deployment nginx \
  --min=2 \
  --max=10 \
  --cpu-percent=70
```

### 🖆 List Horizontal Pod Autoscalers

```bash
kubectl get hpa
```

### 🖆 Display HPA Across All Namespaces

```bash
kubectl get hpa -A
```

### 🖆 Describe an HPA

```bash
kubectl describe hpa <hpa-name>
```

### 🖆 Delete an HPA

```bash
kubectl delete hpa <hpa-name>
```

### 🖆 List Vertical Pod Autoscalers

```bash
kubectl get vpa
```

Vertical Pod Autoscaling requires the relevant VPA components to be installed in the cluster.

# 🗁 Labels and Annotations

### 🖆 Add a Label to a Pod

```bash
kubectl label pod <pod-name> app=backend
```

### 🖆 Update a Label

```bash
kubectl label pod <pod-name> app=frontend --overwrite
```

### 🖆 Remove a Label

```bash
kubectl label pod <pod-name> app-
```

### 🖆 Display Labels

```bash
kubectl get pods --show-labels
```

### 🖆 Filter Resources by Label

```bash
kubectl get pods -l app=backend
```

### 🖆 Add an Annotation

```bash
kubectl annotate pod <pod-name> description="Backend application"
```

### 🖆 Update an Annotation

```bash
kubectl annotate pod <pod-name> description="Updated backend" --overwrite
```

### 🖆 Remove an Annotation

```bash
kubectl annotate pod <pod-name> description-
```

### 🖆 Display Annotations

```bash
kubectl get pod <pod-name> -o yaml
```

# 🗁 RBAC and Security Commands

Role-Based Access Control (RBAC) controls which users and service accounts can perform actions on Kubernetes resources.

### 🖆 List Roles

```bash
kubectl get roles
```

### 🖆 List ClusterRoles

```bash
kubectl get clusterroles
```

### 🖆 List RoleBindings

```bash
kubectl get rolebindings
```

### 🖆 List ClusterRoleBindings

```bash
kubectl get clusterrolebindings
```

### 🖆 Describe a Role

```bash
kubectl describe role <role-name>
```

### 🖆 Describe a ClusterRole

```bash
kubectl describe clusterrole <clusterrole-name>
```

### 🖆 Create a Role

```bash
kubectl create role pod-reader \
  --verb=get,list,watch \
  --resource=pods
```

### 🖆 Create a RoleBinding

```bash
kubectl create rolebinding read-pods \
  --role=pod-reader \
  --user=developer
```

### 🖆 Create a ClusterRoleBinding

```bash
kubectl create clusterrolebinding cluster-reader \
  --clusterrole=view \
  --user=developer
```

### 🖆 Check Authorization for the Current User

```bash
kubectl auth can-i get pods
```

### 🖆 Check Whether a User Can Delete Deployments

```bash
kubectl auth can-i delete deployments --as=developer
```

### 🖆 Check Permissions in a Namespace

```bash
kubectl auth can-i create pods -n development
```

### 🖆 Display All Permissions for the Current User

```bash
kubectl auth can-i --list
```

### 🖆 Display Permissions for a ServiceAccount

```bash
kubectl auth can-i get pods \
  --as=system:serviceaccount:development:app-sa
```

### 🖆 List ServiceAccounts

```bash
kubectl get serviceaccounts
```

### 🖆 Create a ServiceAccount

```bash
kubectl create serviceaccount app-sa
```

### 🖆 Describe a ServiceAccount

```bash
kubectl describe serviceaccount app-sa
```

### 🖆 Delete a ServiceAccount

```bash
kubectl delete serviceaccount app-sa
```

### 🖆 List NetworkPolicies

```bash
kubectl get networkpolicies
```

### 🖆 Describe a NetworkPolicy

```bash
kubectl describe networkpolicy <policy-name>
```

# 🗁 Apply, Patch, Edit, and Delete Resources

### 🖆 Apply a Single YAML File

```bash
kubectl apply -f deployment.yaml
```

### 🖆 Apply All YAML Files in a Directory

```bash
kubectl apply -f ./manifests/
```

### 🖆 Apply Resources Recursively

```bash
kubectl apply -R -f ./kubernetes/
```

### 🖆 Apply a Remote Manifest

```bash
kubectl apply -f https://example.com/deployment.yaml
```

### 🖆 Preview Changes Before Applying

```bash
kubectl diff -f deployment.yaml
```

### 🖆 Perform a Server-Side Dry Run

```bash
kubectl apply --dry-run=server -f deployment.yaml
```

### 🖆 Perform a Client-Side Dry Run

```bash
kubectl apply --dry-run=client -f deployment.yaml
```

### 🖆 Display a Resource as YAML

```bash
kubectl get deployment nginx -o yaml
```

### 🖆 Display a Resource as JSON

```bash
kubectl get deployment nginx -o json
```

### 🖆 Edit a Resource

```bash
kubectl edit deployment nginx
```

### 🖆 Patch a Resource

```bash
kubectl patch deployment nginx \
  -p '{"spec":{"replicas":3}}'
```

### 🖆 Apply a Strategic Merge Patch

```bash
kubectl patch deployment nginx \
  --type=strategic \
  -p '{"spec":{"replicas":3}}'
```

### 🖆 Apply a JSON Patch

```bash
kubectl patch deployment nginx \
  --type=json \
  -p='[{"op":"replace","path":"/spec/replicas","value":3}]'
```

### 🖆 Delete a Resource Using a Manifest

```bash
kubectl delete -f deployment.yaml
```

### 🖆 Delete All Resources of a Type in a Namespace

```bash
kubectl delete pods --all -n development
```

### 🖆 Delete Resources by Label

```bash
kubectl delete all -l app=nginx
```

`kubectl delete all` only targets resource types included in the `all` category. It does not necessarily delete ConfigMaps, Secrets, PersistentVolumeClaims, or every other resource.

# 🗁 Output Formatting and Filtering

### 🖆 Display Resources as YAML

```bash
kubectl get pods -o yaml
```

### 🖆 Display Resources as JSON

```bash
kubectl get pods -o json
```

### 🖆 Display Resource Names Only

```bash
kubectl get pods -o name
```

### 🖆 Display Custom Columns

```bash
kubectl get pods \
  -o custom-columns=NAME:.metadata.name,STATUS:.status.phase,NODE:.spec.nodeName
```

### 🖆 Display Resources Without Headers

```bash
kubectl get pods --no-headers
```

### 🖆 Sort Pods by Creation Time

```bash
kubectl get pods --sort-by=.metadata.creationTimestamp
```

### 🖆 Sort Nodes by Name

```bash
kubectl get nodes --sort-by=.metadata.name
```

### 🖆 Display Pod IP Addresses

```bash
kubectl get pods -o wide
```

### 🖆 Display Pod Node Assignment

```bash
kubectl get pods \
  -o custom-columns=NAME:.metadata.name,NODE:.spec.nodeName
```

### 🖆 Display Deployment Replicas

```bash
kubectl get deployments \
  -o custom-columns=NAME:.metadata.name,DESIRED:.spec.replicas,READY:.status.readyReplicas
```

### 🖆 Filter Pods by Field Selector

```bash
kubectl get pods --field-selector=status.phase=Running
```

### 🖆 Find Pods Assigned to a Specific Node

```bash
kubectl get pods -A \
  --field-selector=spec.nodeName=<node-name>
```

# 🗁 Troubleshooting and Debugging

### 🖆 Describe a Pod

```bash
kubectl describe pod <pod-name>
```

### 🖆 Display Recent Events

```bash
kubectl get events --sort-by=.metadata.creationTimestamp
```

### 🖆 Display Events Across All Namespaces

```bash
kubectl get events -A --sort-by=.metadata.creationTimestamp
```

### 🖆 Display Pod Logs

```bash
kubectl logs <pod-name>
```

### 🖆 Display Previous Container Logs

```bash
kubectl logs <pod-name> --previous
```

### 🖆 Follow Logs from All Containers

```bash
kubectl logs <pod-name> --all-containers=true -f
```

### 🖆 Inspect Pod Configuration

```bash
kubectl get pod <pod-name> -o yaml
```

### 🖆 Inspect Pod Status

```bash
kubectl get pod <pod-name> -o jsonpath='{.status.phase}'
```

### 🖆 Inspect Container States

```bash
kubectl get pod <pod-name> \
  -o jsonpath='{.status.containerStatuses[*].state}'
```

### 🖆 Inspect Pod Conditions

```bash
kubectl get pod <pod-name> \
  -o jsonpath='{.status.conditions[*].type}'
```

### 🖆 Check Pod Restart Counts

```bash
kubectl get pods \
  -o custom-columns=NAME:.metadata.name,RESTARTS:.status.containerStatuses[*].restartCount
```

### 🖆 Check Node Conditions

```bash
kubectl describe node <node-name>
```

### 🖆 Check Deployment Rollout

```bash
kubectl rollout status deployment/<deployment-name>
```

### 🖆 Check Deployment Events

```bash
kubectl describe deployment <deployment-name>
```

### 🖆 Debug a Running Pod

```bash
kubectl debug -it <pod-name> --image=busybox --target=<container-name>
```

### 🖆 Create a Temporary Debug Pod

```bash
kubectl run debug-pod \
  --image=busybox \
  -it --rm \
  --restart=Never \
  -- sh
```

### 🖆 Create a Node Debugging Session

```bash
kubectl debug node/<node-name> -it --image=busybox
```

### 🖆 Attach an Ephemeral Debug Container

```bash
kubectl debug -it <pod-name> \
  --image=busybox \
  --target=<container-name>
```

### 🖆 Check DNS Resolution from a Temporary Pod

```bash
kubectl run dns-test \
  --image=busybox \
  -it --rm \
  --restart=Never \
  -- nslookup kubernetes.default
```

### 🖆 Test Service Connectivity

```bash
kubectl run network-test \
  --image=curlimages/curl \
  -it --rm \
  --restart=Never \
  -- curl http://nginx-service
```

# 🗁 Resource Discovery and API Commands

### 🖆 List Available API Resources

```bash
kubectl api-resources
```

### 🖆 List Resources in a Specific API Group

```bash
kubectl api-resources --api-group=apps
```

### 🖆 List Namespaced Resources

```bash
kubectl api-resources --namespaced=true
```

### 🖆 List Cluster-Scoped Resources

```bash
kubectl api-resources --namespaced=false
```

### 🖆 Display Supported API Versions

```bash
kubectl api-versions
```

### 🖆 Explain a Deployment

```bash
kubectl explain deployment
```

### 🖆 Explain Pod Container Fields

```bash
kubectl explain pod.spec.containers
```

### 🖆 Display Recursive Resource Documentation

```bash
kubectl explain deployment --recursive
```

# 🗁 Helm Commands

Helm is a package manager for Kubernetes that uses charts to define, install, upgrade, and manage applications.

### 🖆 Check Helm Version

```bash
helm version
```

### 🖆 Display Helm Help

```bash
helm help
```

### 🖆 Add a Chart Repository

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
```

### 🖆 List Chart Repositories

```bash
helm repo list
```

### 🖆 Update Chart Repositories

```bash
helm repo update
```

### 🖆 Search for a Chart in Repositories

```bash
helm search repo nginx
```

### 🖆 Search for Charts on Artifact Hub

```bash
helm search hub nginx
```

### 🖆 Install a Chart

```bash
helm install my-release bitnami/nginx
```

### 🖆 Install a Chart in a Namespace

```bash
helm install my-release bitnami/nginx \
  --namespace=development \
  --create-namespace
```

### 🖆 Install a Chart with Custom Values

```bash
helm install my-release bitnami/nginx \
  -f values.yaml
```

### 🖆 Install a Chart with a Specific Version

```bash
helm install my-release bitnami/nginx \
  --version 18.0.0
```

### 🖆 List Releases

```bash
helm list
```

### 🖆 List Releases Across All Namespaces

```bash
helm list -A
```

### 🖆 Display Release Information

```bash
helm status my-release
```

### 🖆 Display Release History

```bash
helm history my-release
```

### 🖆 Upgrade a Release

```bash
helm upgrade my-release bitnami/nginx
```

### 🖆 Upgrade a Release with Custom Values

```bash
helm upgrade my-release bitnami/nginx \
  -f values.yaml
```

### 🖆 Install or Upgrade a Release

```bash
helm upgrade --install my-release bitnami/nginx
```

### 🖆 Roll Back a Release

```bash
helm rollback my-release 1
```

### 🖆 Uninstall a Release

```bash
helm uninstall my-release
```

### 🖆 Render Templates Without Installing

```bash
helm template my-release bitnami/nginx
```

### 🖆 Validate a Chart

```bash
helm lint ./my-chart
```

### 🖆 Display Chart Information

```bash
helm show chart bitnami/nginx
```

### 🖆 Display Chart Values

```bash
helm show values bitnami/nginx
```

### 🖆 Package a Chart

```bash
helm package ./my-chart
```

# 🗁 Kustomize Commands

Kustomize customizes Kubernetes YAML manifests without requiring template engines. It is integrated into `kubectl`.

### 🖆 Build Resources from a Kustomization Directory

```bash
kubectl kustomize ./k8s/
```

### 🖆 Apply Kustomize Resources

```bash
kubectl apply -k ./k8s/
```

### 🖆 Delete Kustomize Resources

```bash
kubectl delete -k ./k8s/
```

### 🖆 Build and Save Customized Manifests

```bash
kubectl kustomize ./k8s/ > generated.yaml
```

# 🗁 Common Kubernetes Workflows

### 🖆 Deploy an NGINX Application

```bash
kubectl create deployment nginx --image=nginx
kubectl get deployments
kubectl get pods
kubectl expose deployment nginx --port=80 --type=ClusterIP
kubectl get services
```

### 🖆 Deploy an Application with Three Replicas

```bash
kubectl create deployment web --image=nginx
kubectl scale deployment web --replicas=3
kubectl rollout status deployment/web
kubectl get pods -o wide
```

### 🖆 Update an Application Image

```bash
kubectl set image deployment/web nginx=nginx:1.27
kubectl rollout status deployment/web
```

### 🖆 Roll Back an Application

```bash
kubectl rollout history deployment/web
kubectl rollout undo deployment/web
kubectl rollout status deployment/web
```

### 🖆 Expose an Application for Local Testing

```bash
kubectl expose deployment web \
  --name=web-service \
  --port=80 \
  --target-port=80

kubectl port-forward service/web-service 8080:80
```

### 🖆 Create a Development Namespace

```bash
kubectl create namespace development
kubectl config set-context --current --namespace=development
kubectl get pods
```

### 🖆 Deploy an Application Using YAML

```bash
kubectl apply -f namespace.yaml
kubectl apply -f configmap.yaml
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml

kubectl get all
```

### 🖆 Monitor an Application

```bash
kubectl get pods -w
kubectl get deployments
kubectl get services
kubectl logs -f deployment/web
kubectl top pods
```

### 🖆 Perform Node Maintenance

```bash
kubectl cordon worker-01
kubectl drain worker-01 --ignore-daemonsets
```

After maintenance:

```bash
kubectl uncordon worker-01
kubectl get nodes
```

### 🖆 Deploy an Application Using Helm

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update

helm upgrade --install web bitnami/nginx \
  --namespace=production \
  --create-namespace

helm status web
kubectl get pods -n production
```

# 🗁 Kubernetes Command Quick Reference

| Task | Command |
|---|---|
| Check version | `kubectl version` |
| Cluster information | `kubectl cluster-info` |
| List nodes | `kubectl get nodes` |
| Describe node | `kubectl describe node <node>` |
| List namespaces | `kubectl get namespaces` |
| Create namespace | `kubectl create namespace <name>` |
| List Pods | `kubectl get pods` |
| List all Pods | `kubectl get pods -A` |
| Describe Pod | `kubectl describe pod <pod>` |
| Create Pod | `kubectl run <name> --image=<image>` |
| Delete Pod | `kubectl delete pod <pod>` |
| View logs | `kubectl logs <pod>` |
| Follow logs | `kubectl logs -f <pod>` |
| Execute command | `kubectl exec <pod> -- <command>` |
| Open Pod shell | `kubectl exec -it <pod> -- sh` |
| List Deployments | `kubectl get deployments` |
| Create Deployment | `kubectl create deployment <name> --image=<image>` |
| Scale Deployment | `kubectl scale deployment <name> --replicas=3` |
| Update image | `kubectl set image deployment/<name> <container>=<image>` |
| Rollout status | `kubectl rollout status deployment/<name>` |
| Rollback | `kubectl rollout undo deployment/<name>` |
| Restart Deployment | `kubectl rollout restart deployment/<name>` |
| List Services | `kubectl get services` |
| Expose Deployment | `kubectl expose deployment <name> --port=80` |
| Port forward | `kubectl port-forward service/<name> 8080:80` |
| List Ingress | `kubectl get ingress` |
| List ConfigMaps | `kubectl get configmaps` |
| Create ConfigMap | `kubectl create configmap <name> --from-file=<file>` |
| List Secrets | `kubectl get secrets` |
| Create Secret | `kubectl create secret generic <name>` |
| List PersistentVolumes | `kubectl get pv` |
| List PersistentVolumeClaims | `kubectl get pvc` |
| List StorageClasses | `kubectl get storageclass` |
| List Jobs | `kubectl get jobs` |
| List CronJobs | `kubectl get cronjobs` |
| List DaemonSets | `kubectl get daemonsets` |
| List StatefulSets | `kubectl get statefulsets` |
| List events | `kubectl get events -A` |
| Resource usage | `kubectl top nodes` |
| Pod resource usage | `kubectl top pods` |
| Apply manifest | `kubectl apply -f <file>` |
| Delete manifest resources | `kubectl delete -f <file>` |
| Edit resource | `kubectl edit <type> <name>` |
| Patch resource | `kubectl patch <type> <name>` |
| Check permissions | `kubectl auth can-i <verb> <resource>` |
| Current context | `kubectl config current-context` |
| Switch context | `kubectl config use-context <context>` |
| Helm releases | `helm list -A` |
| Install Helm chart | `helm install <release> <chart>` |
| Upgrade Helm release | `helm upgrade <release> <chart>` |
| Uninstall Helm release | `helm uninstall <release>` |
| Apply Kustomize | `kubectl apply -k <directory>` |

# 🗁 Important Kubernetes Best Practices

* Prefer declarative resource management using version-controlled YAML manifests.
* Use Deployments for stateless applications and StatefulSets for workloads requiring stable identities and storage.
* Define CPU and memory requests and limits for application containers.
* Use readiness, liveness, and startup probes appropriately.
* Organize resources using namespaces.
* Apply labels and annotations consistently.
* Use RBAC with least-privilege permissions.
* Store sensitive information in Secrets and integrate external secret-management systems where appropriate.
* Enable encryption at rest for sensitive cluster data.
* Use NetworkPolicies to control Pod-to-Pod communication where supported by the network plugin.
* Use resource quotas and LimitRanges to control namespace resource consumption.
* Configure Pod disruption budgets for workloads that require availability during voluntary disruptions.
* Use rolling updates and verify rollout status after deployments.
* Keep container images versioned and scan them for vulnerabilities.
* Avoid using privileged containers unless there is a clear operational requirement.
* Use dedicated service accounts for workloads.
* Monitor cluster events, Pod logs, node health, and resource consumption.
* Back up important application data and cluster configuration.
* Validate manifests before applying them to production.
* Use Helm or Kustomize when managing complex environment-specific deployments.
* Review Kubernetes API deprecations before upgrading clusters.

# 🗁 Additional Resources

* Kubernetes official documentation: <https://kubernetes.io/docs/>
* kubectl reference: <https://kubernetes.io/docs/reference/kubectl/>
* kubectl command cheat sheet: <https://kubernetes.io/docs/reference/kubectl/cheatsheet/>
* Kubernetes API reference: <https://kubernetes.io/docs/reference/kubernetes-api/>
* Kubernetes concepts: <https://kubernetes.io/docs/concepts/>
* Kubernetes tasks: <https://kubernetes.io/docs/tasks/>
* Helm documentation: <https://helm.sh/docs/>
* Kustomize documentation: <https://kubectl.docs.kubernetes.io/>
