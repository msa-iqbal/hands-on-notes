# Google Cloud Platform Troubleshooting

Google Cloud Platform (GCP), commonly referred to as Google Cloud, provides infrastructure and managed services for computing, storage, networking, databases, security, analytics, and application development.

GCP troubleshooting involves identifying, diagnosing, and resolving failures across Google Cloud resources and their dependencies.

Common troubleshooting areas include:

* Compute Engine virtual machines.
* Persistent Disk and Cloud Storage.
* Virtual Private Cloud networking.
* Cloud DNS and load balancing.
* Cloud SQL and other database services.
* Google Kubernetes Engine.
* Cloud Run and Cloud Functions.
* Identity and Access Management (IAM).
* Cloud Monitoring and Cloud Logging.
* Billing, quotas, and service availability.

This document explains practical GCP troubleshooting techniques, diagnostic commands, recovery procedures, and operational best practices.

# 🗁 GCP Troubleshooting Architecture

GCP resources depend on multiple interconnected services. A problem with IAM, networking, compute, or storage can affect an entire application.

```mermaid
flowchart TD
    A[User Request] --> B[Cloud Load Balancing]
    B --> C[Compute Engine or Cloud Run]
    C --> D[Cloud SQL]
    C --> E[Cloud Storage]
    F[Cloud IAM] --> C
    F --> D
    G[Cloud Monitoring] --> H[Metrics and Alerts]
    I[Cloud Logging] --> J[Centralized Logs]
    K[Cloud Audit Logs] --> L[Administrative Activity]
    H --> M[Troubleshooting]
    J --> M
    L --> M
```

# 🗁 GCP Troubleshooting Tools

| Tool | Purpose |
|---|---|
| Google Cloud Console | Web-based resource administration |
| Google Cloud CLI (`gcloud`) | Manage Google Cloud resources |
| `gsutil` | Legacy command-line utility for Cloud Storage |
| `gcloud storage` | Cloud Storage administration |
| Cloud Monitoring | Metrics, dashboards, and alerting |
| Cloud Logging | Centralized log collection and analysis |
| Cloud Audit Logs | Administrative and data access activity |
| Network Intelligence Center | Network visibility and diagnostics |
| Connectivity Tests | Analyze network reachability |
| VM Manager | Manage and monitor VM operating systems |
| Cloud Trace | Distributed request tracing |
| Error Reporting | Collect and group application errors |
| Cloud Profiler | Analyze application resource consumption |
| Cloud Asset Inventory | Discover and inspect cloud assets |
| IAM Policy Troubleshooter | Diagnose access permission failures |
| Service Health | Investigate Google Cloud service disruptions |
| Cloud Billing | Investigate resource spending |

# 🗁 Google Cloud CLI Configuration Issues

The Google Cloud CLI is the primary command-line interface for managing Google Cloud resources.

Common problems:

* Google Cloud CLI is not installed.
* Authentication failure.
* Incorrect active account.
* Incorrect project selection.
* Missing IAM permissions.
* Expired credentials.
* API not enabled.
* Incorrect region or zone configuration.

Check the CLI version:

```bash
gcloud version
```

Initialize the CLI:

```bash
gcloud init
```

Authenticate:

```bash
gcloud auth login
```

List authenticated accounts:

```bash
gcloud auth list
```

Display the active configuration:

```bash
gcloud config list
```

List available projects:

```bash
gcloud projects list
```

Select a project:

```bash
gcloud config set project PROJECT_ID
```

Set a default compute region:

```bash
gcloud config set compute/region asia-south1
```

Set a default compute zone:

```bash
gcloud config set compute/zone asia-south1-a
```

Inspect enabled services:

```bash
gcloud services list --enabled
```

Enable a required API:

```bash
gcloud services enable compute.googleapis.com
```

Troubleshooting sequence:

1. Verify the CLI installation.
2. Confirm the authenticated account.
3. Check the active project.
4. Verify the required region and zone.
5. Inspect IAM permissions.
6. Confirm that the required API is enabled.
7. Review authentication and authorization errors.

# 🗁 Compute Engine Virtual Machine Issues

Compute Engine provides virtual machines running on Google Cloud infrastructure.

Common symptoms:

* VM is stopped or unexpectedly terminated.
* VM cannot start.
* SSH or RDP access fails.
* VM startup script fails.
* Boot disk cannot be accessed.
* CPU or memory utilization is high.
* VM experiences network connectivity problems.
* Guest operating system becomes unresponsive.

List VM instances:

```bash
gcloud compute instances list
```

Inspect a VM:

```bash
gcloud compute instances describe VM_NAME \
  --zone=ZONE
```

Start a VM:

```bash
gcloud compute instances start VM_NAME \
  --zone=ZONE
```

Stop a VM:

```bash
gcloud compute instances stop VM_NAME \
  --zone=ZONE
```

Reset a VM:

```bash
gcloud compute instances reset VM_NAME \
  --zone=ZONE
```

Inspect serial port output:

```bash
gcloud compute instances get-serial-port-output VM_NAME \
  --zone=ZONE
```

Troubleshooting:

1. Verify VM status.
2. Inspect instance configuration.
3. Check machine type and resource availability.
4. Review boot disk configuration.
5. Inspect serial port output.
6. Check startup script execution.
7. Verify network interfaces and firewall rules.
8. Review Cloud Monitoring metrics.
9. Inspect guest operating system logs.
10. Check Compute Engine service health.

# 🗁 SSH and RDP Connectivity Issues

Remote access problems can originate from firewall rules, operating system services, authentication, or network configuration.

For Linux VMs, verify:

* SSH service is running.
* TCP port 22 is permitted.
* The correct username is used.
* SSH keys or OS Login are configured.
* The VM has a reachable network path.
* VPC firewall rules allow the connection.
* IAM permissions are sufficient when OS Login is used.

Connect through Google Cloud CLI:

```bash
gcloud compute ssh VM_NAME \
  --zone=ZONE
```

For Windows VMs, verify:

* Remote Desktop Services is running.
* TCP port 3389 is permitted.
* Windows Firewall allows RDP.
* Correct credentials are used.
* The VM is reachable through the intended access method.

Inspect VM network interfaces:

```bash
gcloud compute instances describe VM_NAME \
  --zone=ZONE \
  --format="yaml(networkInterfaces)"
```

List firewall rules:

```bash
gcloud compute firewall-rules list
```

Troubleshooting sequence:

1. Confirm that the VM is running.
2. Identify the intended connection method.
3. Verify external or internal IP configuration.
4. Inspect VPC firewall rules.
5. Check routes and network connectivity.
6. Verify SSH or RDP service status.
7. Inspect OS Login or account permissions.
8. Review serial console output when normal access fails.

# 🗁 VM Boot and Startup Issues

A Compute Engine VM may fail to boot because of operating system corruption, disk problems, startup script failures, or infrastructure conditions.

Common causes:

* Corrupted bootloader.
* Invalid operating system configuration.
* Missing boot disk.
* Incorrect boot disk image.
* Filesystem errors.
* Startup script failure.
* Insufficient resources.
* Guest environment or agent problems.

Inspect instance details:

```bash
gcloud compute instances describe VM_NAME \
  --zone=ZONE
```

Inspect serial output:

```bash
gcloud compute instances get-serial-port-output VM_NAME \
  --zone=ZONE \
  --port=1
```

Troubleshooting:

1. Inspect VM status and recent operations.
2. Review serial console output.
3. Check boot disk attachment.
4. Verify boot disk configuration.
5. Inspect startup scripts.
6. Review guest operating system errors.
7. Check available VM resources.
8. Use a recovery VM or disk attachment workflow when the original operating system cannot boot.

# 🗁 Persistent Disk Issues

Persistent Disk provides durable block storage for Compute Engine instances.

Common problems:

* Disk attachment failure.
* Disk performance degradation.
* Insufficient storage capacity.
* Filesystem corruption.
* Incorrect disk mode.
* Boot disk failure.
* Snapshot creation failure.
* Disk encryption or access configuration problems.

List disks:

```bash
gcloud compute disks list
```

Inspect a disk:

```bash
gcloud compute disks describe DISK_NAME \
  --zone=ZONE
```

List disk snapshots:

```bash
gcloud compute snapshots list
```

Inspect attached disks:

```bash
gcloud compute instances describe VM_NAME \
  --zone=ZONE \
  --format="yaml(disks)"
```

Troubleshooting:

1. Verify disk status.
2. Confirm the correct zone or region.
3. Inspect disk attachment configuration.
4. Check read-only or read-write mode.
5. Review disk capacity.
6. Inspect disk latency and IOPS metrics.
7. Check filesystem health inside the guest OS.
8. Verify snapshot and backup availability.
9. Investigate encryption configuration if access fails.

Inside a Linux VM:

```bash
lsblk
df -h
sudo dmesg | tail -50
```

Create a snapshot:

```bash
gcloud compute disks snapshot DISK_NAME \
  --zone=ZONE \
  --snapshot-names=backup-snapshot
```

Establish an appropriate recovery point before performing destructive disk or filesystem operations.

# 🗁 Cloud Storage Issues

Google Cloud Storage provides object storage through buckets and objects.

Common problems:

* Bucket access denied.
* Object not found.
* Authentication failure.
* Incorrect IAM permissions.
* Public access prevention.
* Retention policy restrictions.
* VPC Service Controls restrictions.
* Incorrect bucket location.
* Network connectivity failure.

List buckets:

```bash
gcloud storage buckets list
```

Inspect a bucket:

```bash
gcloud storage buckets describe gs://BUCKET_NAME
```

List objects:

```bash
gcloud storage ls gs://BUCKET_NAME
```

Copy an object:

```bash
gcloud storage cp local-file.txt \
  gs://BUCKET_NAME/
```

Inspect IAM policy:

```bash
gcloud storage buckets get-iam-policy \
  gs://BUCKET_NAME
```

Troubleshooting:

1. Verify bucket and object names.
2. Confirm the active project.
3. Check the authenticated identity.
4. Inspect bucket-level IAM policies.
5. Verify object-level permissions where applicable.
6. Review retention and object hold settings.
7. Check public access prevention.
8. Inspect VPC Service Controls configuration.
9. Review Cloud Audit Logs for denied operations.

# 🗁 VPC Networking Issues

Google Cloud Virtual Private Cloud provides networking for cloud resources.

Common problems:

* Incorrect subnet configuration.
* Missing firewall rule.
* Incorrect routing.
* Overlapping IP ranges.
* VPC peering failure.
* Shared VPC permission problems.
* Cloud NAT configuration failure.
* VPN tunnel failure.
* Private Google Access configuration problems.

List VPC networks:

```bash
gcloud compute networks list
```

List subnets:

```bash
gcloud compute networks subnets list
```

Inspect a network:

```bash
gcloud compute networks describe VPC_NAME
```

List routes:

```bash
gcloud compute routes list
```

Inspect a subnet:

```bash
gcloud compute networks subnets describe SUBNET_NAME \
  --region=REGION
```

Troubleshooting:

1. Identify source and destination resources.
2. Confirm VPC and subnet membership.
3. Verify IP address ranges.
4. Inspect firewall rules.
5. Review route configuration.
6. Check VPC peering state.
7. Verify Shared VPC permissions.
8. Inspect Cloud NAT and VPN configuration.
9. Use Network Intelligence Center diagnostics.

# 🗁 Firewall Rule Issues

Google Cloud VPC firewall rules control network traffic for VM instances and supported network endpoints.

Common problems:

* Missing ingress rule.
* Missing egress rule.
* Incorrect priority.
* Incorrect target tags.
* Incorrect target service account.
* Wrong source IP range.
* Wrong protocol or port.
* Firewall rule disabled.
* Hierarchical firewall policy restrictions.

List firewall rules:

```bash
gcloud compute firewall-rules list
```

Inspect a firewall rule:

```bash
gcloud compute firewall-rules describe RULE_NAME
```

Create an ingress rule:

```bash
gcloud compute firewall-rules create allow-http \
  --network=VPC_NAME \
  --direction=INGRESS \
  --action=ALLOW \
  --rules=tcp:80 \
  --source-ranges=10.0.0.0/8
```

Troubleshooting:

1. Identify the required traffic direction.
2. Determine source and destination.
3. Verify protocol and port.
4. Inspect firewall priority.
5. Check target tags or service accounts.
6. Review applicable hierarchical firewall policies.
7. Check implied firewall behavior.
8. Test connectivity again.

Google Cloud firewall evaluation also involves hierarchical policies and other network controls. A single VPC firewall rule may not explain the complete traffic path.

# 🗁 Routing and VPC Peering Issues

Routing failures can prevent communication between resources in different subnets, VPC networks, or external networks.

Common causes:

* Missing route.
* Incorrect next hop.
* Route priority conflict.
* Overlapping IP ranges.
* Peering not established.
* Custom route import/export configuration.
* VPN route propagation failure.
* Incorrect dynamic routing configuration.

List routes:

```bash
gcloud compute routes list
```

Inspect a route:

```bash
gcloud compute routes describe ROUTE_NAME
```

List VPC peerings:

```bash
gcloud compute networks peerings list \
  --network=VPC_NAME
```

Inspect VPC peering:

```bash
gcloud compute networks peerings describe PEERING_NAME \
  --network=VPC_NAME
```

Troubleshooting:

1. Identify source and destination CIDR ranges.
2. Check for overlapping address spaces.
3. Inspect route tables.
4. Verify next-hop configuration.
5. Confirm peering state.
6. Review custom route exchange settings.
7. Check Cloud VPN and Cloud Router configuration.
8. Test the network path.

# 🗁 Cloud Load Balancing Issues

Google Cloud Load Balancing distributes traffic across backend services.

Common problems:

* Backend service unhealthy.
* Health check failure.
* Incorrect backend configuration.
* Firewall restrictions.
* Incorrect frontend configuration.
* TLS certificate problems.
* URL map configuration errors.
* Backend timeout.
* Application not listening on the expected port.

List forwarding rules:

```bash
gcloud compute forwarding-rules list
```

List backend services:

```bash
gcloud compute backend-services list
```

Inspect a backend service:

```bash
gcloud compute backend-services describe BACKEND_NAME \
  --global
```

Inspect backend health:

```bash
gcloud compute backend-services get-health BACKEND_NAME \
  --global
```

Troubleshooting:

1. Inspect forwarding rule configuration.
2. Verify frontend IP and port.
3. Review backend service configuration.
4. Check backend instance groups or network endpoint groups.
5. Inspect health check configuration.
6. Verify firewall access from health check sources.
7. Confirm backend application availability.
8. Review TLS and URL map configuration.
9. Analyze load balancer logs.

# 🗁 Cloud DNS Issues

Cloud DNS provides managed DNS hosting and name resolution.

Common problems:

* Incorrect DNS records.
* Missing record sets.
* Incorrect record type.
* DNS propagation delay.
* Incorrect name servers.
* Private zone visibility problems.
* DNS forwarding failure.
* Incorrect VPC authorization.

List managed zones:

```bash
gcloud dns managed-zones list
```

Inspect a DNS zone:

```bash
gcloud dns managed-zones describe ZONE_NAME
```

List DNS records:

```bash
gcloud dns record-sets list \
  --zone=ZONE_NAME
```

Test DNS resolution:

```bash
dig example.com
```

Troubleshooting:

1. Confirm the DNS zone.
2. Inspect record names and types.
3. Verify record values and TTL.
4. Check authoritative name servers.
5. Inspect private zone authorization.
6. Verify DNS forwarding configuration.
7. Test from the relevant network.
8. Review caching and propagation behavior.

# 🗁 Cloud SQL Issues

Cloud SQL provides managed relational database services for MySQL, PostgreSQL, and SQL Server.

Common problems:

* Database instance unavailable.
* Connection timeout.
* Authentication failure.
* Firewall or network restrictions.
* Private IP connectivity failure.
* Connection exhaustion.
* High CPU or storage utilization.
* Slow queries.
* Backup or replication problems.

List Cloud SQL instances:

```bash
gcloud sql instances list
```

Inspect an instance:

```bash
gcloud sql instances describe INSTANCE_NAME
```

View database users:

```bash
gcloud sql users list \
  --instance=INSTANCE_NAME
```

Inspect database operations:

```bash
gcloud sql operations list \
  --instance=INSTANCE_NAME
```

Troubleshooting:

1. Verify instance state.
2. Check database version and configuration.
3. Confirm hostname or IP address.
4. Inspect network connectivity.
5. Verify user credentials.
6. Check database permissions.
7. Review connection limits.
8. Inspect CPU, memory, and storage metrics.
9. Analyze slow queries.
10. Verify backups and high availability configuration.

# 🗁 Google Kubernetes Engine Issues

Google Kubernetes Engine (GKE) provides managed Kubernetes clusters.

Common problems:

* Nodes not ready.
* Pods stuck in Pending.
* Pods repeatedly restarting.
* Image pull failures.
* Service unavailable.
* Ingress configuration failure.
* Persistent volume mounting failure.
* Cluster networking problems.
* Insufficient CPU or memory.
* IAM or Workload Identity configuration failure.

Get cluster credentials:

```bash
gcloud container clusters get-credentials CLUSTER_NAME \
  --region=REGION
```

List clusters:

```bash
gcloud container clusters list
```

List nodes:

```bash
kubectl get nodes
```

List pods:

```bash
kubectl get pods -A
```

Inspect a pod:

```bash
kubectl describe pod POD_NAME \
  -n NAMESPACE
```

View pod logs:

```bash
kubectl logs POD_NAME \
  -n NAMESPACE
```

Inspect recent events:

```bash
kubectl get events \
  -n NAMESPACE \
  --sort-by=.metadata.creationTimestamp
```

Troubleshooting:

1. Verify cluster status.
2. Check node readiness.
3. Inspect pod scheduling events.
4. Review container logs.
5. Check image registry access.
6. Inspect resource requests and limits.
7. Verify service selectors and endpoints.
8. Check ingress and load balancer configuration.
9. Inspect persistent volume claims.
10. Verify IAM and Workload Identity permissions.

# 🗁 Cloud Run Issues

Cloud Run runs containerized applications in a managed serverless environment.

Common problems:

* Container fails to start.
* Container does not listen on the expected port.
* Revision deployment fails.
* Application returns HTTP 500 errors.
* Request timeout.
* IAM authentication failure.
* Container image access denied.
* Insufficient memory.
* Incorrect environment variables.

List Cloud Run services:

```bash
gcloud run services list \
  --region=REGION
```

Inspect a service:

```bash
gcloud run services describe SERVICE_NAME \
  --region=REGION
```

List revisions:

```bash
gcloud run revisions list \
  --service=SERVICE_NAME \
  --region=REGION
```

Read service logs:

```bash
gcloud logging read \
  'resource.type="cloud_run_revision"' \
  --limit=50
```

Troubleshooting:

1. Inspect deployment status.
2. Review revision logs.
3. Verify the container image.
4. Confirm the application listens on the configured port.
5. Check environment variables.
6. Review memory and CPU allocation.
7. Verify service account permissions.
8. Inspect ingress and authentication settings.
9. Test the service endpoint.

# 🗁 Cloud Functions Issues

Cloud Functions provides event-driven serverless execution. Its current generation is commonly managed through the Cloud Functions v2 API and Cloud Run infrastructure.

Common problems:

* Function deployment failure.
* Trigger configuration failure.
* Runtime startup error.
* Missing dependency.
* Function timeout.
* Event delivery failure.
* Insufficient service account permissions.
* Storage or network access failure.

List functions:

```bash
gcloud functions list \
  --regions=REGION
```

Inspect a function:

```bash
gcloud functions describe FUNCTION_NAME \
  --region=REGION
```

Read function logs:

```bash
gcloud functions logs read FUNCTION_NAME \
  --region=REGION
```

Troubleshooting:

1. Verify function deployment status.
2. Check runtime configuration.
3. Inspect trigger configuration.
4. Review execution logs.
5. Verify dependency installation.
6. Check timeout and memory settings.
7. Inspect service account permissions.
8. Verify event source configuration.
9. Test the function independently where possible.

# 🗁 Cloud IAM and Access Issues

Google Cloud IAM controls who can access resources and which operations they can perform.

Common problems:

* Permission denied.
* Missing IAM role.
* Incorrect project selection.
* Wrong service account.
* Missing service account impersonation permission.
* Organization policy restriction.
* Conditional access or authentication issue.
* Workload Identity configuration failure.

Inspect the active account:

```bash
gcloud auth list
```

Inspect the active project:

```bash
gcloud config get-value project
```

Get project IAM policy:

```bash
gcloud projects get-iam-policy PROJECT_ID
```

Inspect a service account:

```bash
gcloud iam service-accounts describe \
  SERVICE_ACCOUNT_EMAIL
```

List service accounts:

```bash
gcloud iam service-accounts list
```

Troubleshooting:

1. Identify the requesting principal.
2. Confirm the active account and project.
3. Inspect the required permission.
4. Review project, folder, and organization policies.
5. Check inherited IAM bindings.
6. Verify service account configuration.
7. Inspect service account impersonation permissions.
8. Review organization policy constraints.
9. Use Policy Troubleshooter to identify the permission decision.

# 🗁 Cloud Monitoring and Logging Issues

Cloud Monitoring collects metrics, creates dashboards, and evaluates alert policies.

Cloud Logging collects and stores log entries from Google Cloud services and applications.

Common problems:

* Missing metrics.
* Missing log entries.
* Incorrect log filter.
* Monitoring agent failure.
* Alert policy not triggering.
* Notification delivery failure.
* Log bucket configuration problem.
* Incorrect metric scope.

List log entries:

```bash
gcloud logging read \
  'severity>=ERROR' \
  --limit=50
```

Read logs for a Compute Engine VM:

```bash
gcloud logging read \
  'resource.type="gce_instance"' \
  --limit=50
```

Inspect alert policies:

```bash
gcloud monitoring policies list
```

Troubleshooting:

1. Verify the monitored resource.
2. Check whether the service produces logs.
3. Inspect logging permissions.
4. Validate log filters.
5. Review log bucket configuration.
6. Check monitoring scope.
7. Inspect metric collection.
8. Verify alert conditions and evaluation periods.
9. Review notification channel configuration.

# 🗁 Google Cloud API Issues

Google Cloud services expose APIs that must be enabled and accessible to the calling identity.

Common problems:

* API not enabled.
* API request quota exceeded.
* Invalid API request.
* Authentication failure.
* Permission denied.
* Incorrect endpoint.
* Service unavailable.
* Billing account restrictions.

List enabled APIs:

```bash
gcloud services list \
  --enabled
```

Enable an API:

```bash
gcloud services enable SERVICE_NAME.googleapis.com
```

Inspect service usage:

```bash
gcloud services list \
  --available
```

Troubleshooting:

1. Identify the API and method.
2. Confirm the correct project.
3. Check whether the API is enabled.
4. Verify caller authentication.
5. Inspect required IAM permissions.
6. Review quota and rate limits.
7. Check request parameters.
8. Inspect service status and error details.

# 🗁 Quota and Resource Availability Issues

Google Cloud enforces quotas and resource limits to manage service capacity and protect infrastructure.

Common symptoms:

* Resource creation rejected.
* CPU quota exceeded.
* IP address allocation failure.
* API rate limit exceeded.
* GPU allocation unavailable.
* Insufficient regional capacity.
* Storage or database limits reached.

Common causes:

* Project quota exhausted.
* Regional resource limits.
* Unsupported machine type.
* Insufficient available capacity.
* API request rate too high.
* Organization policy restrictions.

Troubleshooting:

1. Identify the failed resource operation.
2. Inspect the returned error message.
3. Review quotas in the Google Cloud Console.
4. Check project and regional limits.
5. Verify available resource capacity.
6. Inspect organization policies.
7. Request a quota increase when appropriate.
8. Consider another supported region or machine configuration.

# 🗁 Cloud Billing Issues

Unexpected Google Cloud spending can result from oversized resources, unused infrastructure, storage growth, or excessive data processing.

Common causes:

* Running Compute Engine instances.
* Unattached persistent disks.
* Unused static external IP addresses.
* Excessive Cloud Storage usage.
* High network egress.
* BigQuery query consumption.
* Cloud Logging ingestion growth.
* Overprovisioned GKE clusters.
* Unused load balancers.
* Unnecessary snapshots.

Useful services:

* Cloud Billing.
* Billing Reports.
* Cost Breakdown.
* Cloud Billing Budgets.
* BigQuery billing export.
* Recommender.

Troubleshooting:

1. Identify the billing account and project.
2. Review the billing period.
3. Analyze cost by service and SKU.
4. Identify high-consumption resources.
5. Check unused infrastructure.
6. Review network egress and storage costs.
7. Inspect BigQuery and logging consumption.
8. Configure budget alerts.
9. Apply approved resource optimization.

# 🗁 Google Cloud Service Health Issues

Google Cloud service disruptions can affect resources in specific regions, zones, or services.

Common symptoms:

* VM creation failures.
* Elevated service latency.
* API request failures.
* Database unavailability.
* Networking disruption.
* Regional service degradation.

Troubleshooting:

1. Identify the affected Google Cloud service.
2. Determine the affected region or zone.
3. Review Google Cloud Service Health information.
4. Inspect resource-level status.
5. Check recent operational changes.
6. Determine whether the problem is platform-related.
7. Follow the documented mitigation or recovery guidance.
8. Verify application recovery.

Distinguish between a resource-specific failure and a wider platform incident before making infrastructure changes.

# 🗁 GCP Troubleshooting Workflow

Use a repeatable process to identify root causes and restore service safely.

```mermaid
flowchart TD
    A[Incident Reported] --> B[Identify Project and Resource]
    B --> C[Check Resource Status]
    C --> D[Inspect Service Health]
    D --> E[Review Cloud Monitoring]
    E --> F[Inspect Cloud Logging]
    F --> G[Check IAM and Networking]
    G --> H[Identify Root Cause]
    H --> I[Apply Controlled Remediation]
    I --> J[Test Service]
    J --> K{Recovered?}
    K -->|No| L[Continue Investigation]
    L --> E
    K -->|Yes| M[Monitor and Document]
```

Recommended incident practices:

* Record incident start time.
* Identify the affected project.
* Record resource names and regions.
* Preserve relevant logs.
* Inspect recent infrastructure changes.
* Check platform service health.
* Verify IAM and network dependencies.
* Apply controlled corrective actions.
* Test service functionality.
* Document the root cause and resolution.

# 🗁 GCP Troubleshooting Checklist

**Account and project**

* [ ] Google Cloud CLI is installed and operational.
* [ ] Correct account is authenticated.
* [ ] Correct project is selected.
* [ ] Required APIs are enabled.
* [ ] IAM permissions are verified.
* [ ] Region and zone are correct.

**Compute and storage**

* [ ] Compute Engine VM status is healthy.
* [ ] Boot diagnostics and serial output are reviewed.
* [ ] SSH or RDP connectivity is verified.
* [ ] Persistent Disk configuration is correct.
* [ ] Cloud Storage bucket access is verified.
* [ ] Backup and snapshot availability is confirmed.

**Networking**

* [ ] VPC and subnet configuration is correct.
* [ ] Firewall rules permit required traffic.
* [ ] Routes are correct.
* [ ] VPC peering is operational.
* [ ] Cloud NAT and VPN configuration are verified.
* [ ] DNS resolution is working.
* [ ] Load balancer backend health is checked.

**Applications and databases**

* [ ] Cloud SQL is available.
* [ ] Database connectivity is verified.
* [ ] GKE nodes and pods are healthy.
* [ ] Cloud Run revisions are operational.
* [ ] Cloud Functions triggers are working.
* [ ] Application logs are reviewed.

**Identity and monitoring**

* [ ] Service account configuration is correct.
* [ ] IAM role assignments are verified.
* [ ] Cloud Monitoring metrics are available.
* [ ] Cloud Logging entries are available.
* [ ] Alert policies are configured.
* [ ] Notification channels are operational.

**Recovery and cost**

* [ ] Google Cloud Service Health is checked.
* [ ] Quota and capacity constraints are reviewed.
* [ ] Backups and recovery procedures are verified.
* [ ] Incident actions are documented.
* [ ] Unexpected resource costs are investigated.

# 🗁 Practical Lab: Troubleshoot an Unreachable Compute Engine VM

**Objective:** Diagnose and restore SSH connectivity to a Linux VM.

**Scenario:**

A Linux VM is running, but an administrator cannot connect through SSH.

**Tasks:**

1. Identify the project and VM.
2. Inspect VM status.
3. Review serial port output.
4. Verify the network interface.
5. Check external or internal IP configuration.
6. Inspect VPC firewall rules.
7. Review effective network routes.
8. Verify SSH service status.
9. Inspect OS Login configuration and IAM permissions.
10. Retest SSH connectivity.

**Expected outcome:**

* The source of the connectivity failure is identified.
* The relevant network or operating system configuration is corrected.
* SSH access is restored.
* Corrective actions are documented.

# 🗁 Practical Lab: Troubleshoot Cloud Storage Access Denied

**Objective:** Diagnose an application that cannot access a Cloud Storage object.

**Scenario:**

An application receives a permission error when reading an object from a bucket.

**Tasks:**

1. Identify the application service account.
2. Confirm the active project.
3. Identify the bucket and object.
4. Inspect bucket IAM policy.
5. Verify the required storage permission.
6. Check organization and VPC Service Controls restrictions.
7. Review Cloud Audit Logs.
8. Apply the minimum required IAM permission.
9. Test object access.
10. Document the resolution.

**Expected outcome:**

* The missing permission or access restriction is identified.
* The application can access the required object.
* Excessive permissions are avoided.
* The remediation is documented.

# 🗁 Practical Lab: Troubleshoot an Unhealthy Load Balancer Backend

**Objective:** Investigate an unhealthy backend in Google Cloud Load Balancing.

**Scenario:**

A load balancer reports that one or more backend instances are unhealthy.

**Tasks:**

1. Identify the forwarding rule.
2. Inspect the backend service.
3. Check backend health.
4. Review health check configuration.
5. Verify firewall access for health checks.
6. Inspect backend instance status.
7. Confirm the application listening port.
8. Review load balancer logs.
9. Correct the configuration.
10. Verify backend health recovery.

**Expected outcome:**

* The backend health failure is identified.
* The responsible configuration is corrected.
* Backend instances become healthy.
* Application traffic is successfully routed.

# 🗁 Knowledge Check

1. What is the purpose of the Google Cloud CLI?
2. How can an administrator inspect Compute Engine VM status?
3. What is the purpose of Cloud Monitoring?
4. How does Cloud Logging support troubleshooting?
5. Which command lists Google Cloud firewall rules?
6. What commonly causes Cloud Storage access denied errors?
7. How can an administrator inspect Cloud SQL instances?
8. What is the purpose of GKE?
9. How can Cloud Run revision logs be investigated?
10. What is the role of Google Cloud IAM?
11. How can an administrator inspect load balancer backend health?
12. Which Google Cloud services help investigate unexpected costs?

# 🗁 Key Takeaways

* GCP troubleshooting requires understanding compute, storage, networking, identity, and managed application services.
* Google Cloud CLI provides command-line administration and diagnostics.
* Cloud Monitoring and Cloud Logging provide operational visibility.
* Compute Engine problems often involve boot configuration, disks, operating systems, and networking.
* Cloud Storage access failures commonly involve IAM, retention policies, or network restrictions.
* VPC firewall rules, routes, and peering configuration are essential to network troubleshooting.
* Cloud SQL, GKE, Cloud Run, and Cloud Functions require service-specific diagnostics.
* IAM and service accounts control access to Google Cloud resources.
* Service Health and resource-level diagnostics help distinguish platform incidents from configuration problems.
* Structured investigation, controlled remediation, recovery validation, and incident documentation improve cloud reliability.
