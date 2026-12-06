# Azure Troubleshooting

Microsoft Azure troubleshooting is the process of identifying, diagnosing, and resolving problems across Azure infrastructure, networking, storage, databases, identity, and application services.

Azure provides monitoring, logging, diagnostic, and automation tools that help administrators maintain reliable cloud environments.

This document covers common Azure service failures, diagnostic commands, troubleshooting workflows, and practical recovery techniques.

# 🗁 Azure Troubleshooting Architecture

Azure resources are interconnected. A failure in networking, identity, compute, or storage can affect multiple application components.

```mermaid
flowchart TD
    A[User Request] --> B[Azure Front Door or Load Balancer]
    B --> C[Virtual Machine or App Service]
    C --> D[Azure Database]
    C --> E[Azure Storage]
    F[Azure Monitor] --> G[Metrics and Alerts]
    H[Log Analytics] --> I[Centralized Logs]
    J[Microsoft Entra ID] --> K[Authentication and Authorization]
    G --> L[Troubleshooting]
    I --> L
    K --> L
```

# 🗁 Azure Troubleshooting Tools

| Tool | Purpose |
|---|---|
| Azure Portal | Manage and inspect Azure resources |
| Azure CLI | Execute Azure operations from a terminal |
| Azure PowerShell | Automate Azure administration |
| Azure Monitor | Metrics, logs, alerts, and dashboards |
| Log Analytics | Query centralized diagnostic logs |
| Application Insights | Application performance monitoring |
| Azure Resource Health | Inspect individual resource health |
| Azure Service Health | Investigate Azure service incidents |
| Network Watcher | Diagnose network connectivity |
| Connection Troubleshoot | Test network paths |
| NSG Flow Logs | Analyze network security group traffic where supported |
| Microsoft Entra ID | Identity and authentication management |
| Azure Activity Log | Review subscription-level control-plane activity |
| Azure Advisor | Identify reliability, security, performance, and cost recommendations |

# 🗁 Azure CLI Configuration Issues

Azure CLI problems can prevent administrators from managing subscriptions and resources.

Common causes:

* Azure CLI is not installed.
* Authentication failure.
* Incorrect tenant.
* Incorrect subscription.
* Expired authentication session.
* Insufficient permissions.
* Network connectivity problems.

Check the CLI version:

```bash
az version
```

Sign in:

```bash
az login
```

List subscriptions:

```bash
az account list --output table
```

Inspect the active account:

```bash
az account show
```

Select a subscription:

```bash
az account set \
  --subscription "SUBSCRIPTION_ID"
```

List available tenants:

```bash
az account tenant list
```

Troubleshooting sequence:

1. Verify Azure CLI installation.
2. Authenticate using the appropriate account.
3. Confirm the active tenant.
4. Check the selected subscription.
5. Verify role assignments.
6. Inspect authentication errors.
7. Test access to the target resource.

# 🗁 Virtual Machine Issues

Azure Virtual Machines can experience boot failures, connectivity problems, resource exhaustion, and operating system errors.

Common symptoms:

* VM is stopped or deallocated.
* VM remains in a starting state.
* SSH or RDP connection fails.
* Boot diagnostics report errors.
* CPU or memory utilization is high.
* Disk space is exhausted.
* VM agent is unavailable.
* Network connectivity is interrupted.

List virtual machines:

```bash
az vm list \
  --output table
```

Inspect a VM:

```bash
az vm show \
  --resource-group my-resource-group \
  --name my-vm \
  --show-details
```

Check instance view:

```bash
az vm get-instance-view \
  --resource-group my-resource-group \
  --name my-vm
```

Restart a VM:

```bash
az vm restart \
  --resource-group my-resource-group \
  --name my-vm
```

Start a VM:

```bash
az vm start \
  --resource-group my-resource-group \
  --name my-vm
```

Stop and deallocate a VM:

```bash
az vm deallocate \
  --resource-group my-resource-group \
  --name my-vm
```

Troubleshooting:

1. Inspect the VM provisioning and power state.
2. Check Azure Resource Health.
3. Review boot diagnostics.
4. Verify disk attachment and capacity.
5. Inspect network interface configuration.
6. Check NSG rules and route tables.
7. Review VM agent status.
8. Inspect operating system logs.
9. Check CPU and memory metrics.
10. Use recovery tools when the operating system cannot boot.

# 🗁 SSH and RDP Connectivity Issues

Remote access problems commonly involve incorrect network configuration, operating system services, or authentication.

For Linux VMs, verify:

* SSH service is running.
* TCP port 22 is reachable.
* Correct username and SSH key are used.
* NSG permits the source address.
* Route tables provide a valid path.
* Operating system firewall allows SSH.

SSH example:

```bash
ssh azureuser@203.0.113.10
```

For Windows VMs, verify:

* RDP service is running.
* TCP port 3389 is reachable.
* NSG permits the required source.
* Windows Firewall allows RDP.
* Administrator credentials are valid.
* VM network configuration is correct.

Useful Azure commands:

```bash
az vm list-ip-addresses \
  --resource-group my-resource-group \
  --name my-vm
```

Inspect network interfaces:

```bash
az network nic list \
  --resource-group my-resource-group \
  --output table
```

Azure Bastion provides browser-based or native-client access to supported VMs without requiring direct public IP exposure.

# 🗁 VM Boot and Provisioning Issues

A VM may fail to start because of operating system corruption, disk problems, extensions, or infrastructure conditions.

Common causes:

* Bootloader failure.
* Corrupted operating system files.
* Incorrect boot diagnostics configuration.
* Missing or inaccessible OS disk.
* VM extension failure.
* Unsupported VM configuration.
* Host infrastructure issues.

Troubleshooting:

1. Inspect the VM instance view.
2. Review boot diagnostics screenshots and serial logs.
3. Check Azure Resource Health.
4. Inspect OS disk state.
5. Review recent VM extension operations.
6. Verify VM size and quota availability.
7. Use Serial Console where supported.
8. Follow an appropriate OS disk recovery procedure.

Inspect VM extensions:

```bash
az vm extension list \
  --resource-group my-resource-group \
  --vm-name my-vm \
  --output table
```

Inspect boot diagnostics configuration:

```bash
az vm boot-diagnostics get-boot-log \
  --resource-group my-resource-group \
  --name my-vm
```

# 🗁 Azure Disk Issues

Azure Managed Disks provide persistent block storage for virtual machines.

Common problems:

* Disk attachment failure.
* Incorrect disk configuration.
* Insufficient disk capacity.
* High disk latency.
* Low IOPS or throughput.
* Filesystem corruption.
* Encryption or key access failure.
* Incorrect caching configuration.

List managed disks:

```bash
az disk list \
  --output table
```

Inspect a disk:

```bash
az disk show \
  --resource-group my-resource-group \
  --name my-disk
```

Inspect VM disk attachments:

```bash
az vm show \
  --resource-group my-resource-group \
  --name my-vm \
  --query "storageProfile"
```

Troubleshooting:

1. Verify disk provisioning state.
2. Check attachment status.
3. Inspect disk size and performance tier.
4. Review disk metrics in Azure Monitor.
5. Check guest operating system device detection.
6. Inspect filesystem capacity and health.
7. Verify encryption and key access.
8. Check VM size limits and disk performance capabilities.

Inside a Linux VM:

```bash
lsblk
df -h
sudo dmesg | tail -50
```

Before performing filesystem repair or destructive storage operations, establish an appropriate backup or snapshot.

# 🗁 Azure Blob Storage Issues

Azure Blob Storage problems often involve authentication, authorization, network restrictions, encryption, or incorrect storage configuration.

Common errors:

* Authentication failure.
* Authorization permission mismatch.
* Container not found.
* Blob not found.
* Network access denied.
* Expired SAS token.
* Incorrect storage account endpoint.

List storage accounts:

```bash
az storage account list \
  --output table
```

Inspect a storage account:

```bash
az storage account show \
  --name mystorageaccount \
  --resource-group my-resource-group
```

List containers using Microsoft Entra authentication:

```bash
az storage container list \
  --account-name mystorageaccount \
  --auth-mode login \
  --output table
```

List blobs:

```bash
az storage blob list \
  --account-name mystorageaccount \
  --container-name my-container \
  --auth-mode login \
  --output table
```

Troubleshooting:

1. Verify storage account and container names.
2. Check the storage account endpoint.
3. Confirm identity authentication.
4. Inspect Azure RBAC assignments.
5. Check container-level authorization requirements.
6. Verify SAS token validity and permissions when SAS is used.
7. Inspect firewall and network access settings.
8. Check private endpoint and DNS configuration.
9. Review storage diagnostic logs.

# 🗁 Azure Virtual Network Issues

Azure Virtual Network provides private networking for Azure resources.

Common problems:

* Incorrect subnet configuration.
* Network Security Group restrictions.
* Incorrect route table.
* Missing peering configuration.
* VPN gateway failure.
* DNS resolution problems.
* Private endpoint connectivity failure.
* Firewall restrictions.

List virtual networks:

```bash
az network vnet list \
  --output table
```

List subnets:

```bash
az network vnet subnet list \
  --resource-group my-resource-group \
  --vnet-name my-vnet \
  --output table
```

List network interfaces:

```bash
az network nic list \
  --output table
```

List route tables:

```bash
az network route-table list \
  --output table
```

Troubleshooting sequence:

1. Identify source and destination resources.
2. Verify VNet and subnet configuration.
3. Inspect NSG rules.
4. Review user-defined routes.
5. Check VNet peering configuration.
6. Verify VPN or ExpressRoute connectivity.
7. Inspect DNS settings.
8. Check private endpoint configuration.
9. Use Network Watcher diagnostics.

# 🗁 Network Security Group Issues

Network Security Groups control inbound and outbound traffic for supported Azure network interfaces and subnets.

Common problems:

* Missing inbound rule.
* Missing outbound rule.
* Incorrect priority.
* Incorrect source or destination.
* Incorrect protocol.
* Incorrect port range.
* Conflicting allow and deny rules.
* Incorrect NSG association.

List NSGs:

```bash
az network nsg list \
  --output table
```

Inspect an NSG:

```bash
az network nsg show \
  --resource-group my-resource-group \
  --name my-nsg
```

List NSG rules:

```bash
az network nsg rule list \
  --resource-group my-resource-group \
  --nsg-name my-nsg \
  --output table
```

Troubleshooting:

1. Identify the required traffic direction.
2. Determine source and destination.
3. Verify the required protocol and port.
4. Inspect NSG association.
5. Check rule priorities.
6. Evaluate default security rules.
7. Test connectivity again.

Azure NSG rules are stateful. Evaluate effective security rules and other network controls rather than assuming a single rule explains the entire traffic path.

# 🗁 Routing and VNet Peering Issues

Routing problems can prevent resources from communicating across subnets, VNets, or external networks.

Common causes:

* Missing route.
* Incorrect next hop.
* Incorrect route priority.
* Overlapping address spaces.
* VNet peering not configured.
* Gateway transit misconfiguration.
* VPN route propagation issue.
* Network Virtual Appliance failure.

List effective routes for a network interface:

```bash
az network nic show-effective-route-table \
  --resource-group my-resource-group \
  --name my-nic
```

Inspect VNet peerings:

```bash
az network vnet peering list \
  --resource-group my-resource-group \
  --vnet-name my-vnet \
  --output table
```

List route tables:

```bash
az network route-table list \
  --output table
```

Troubleshooting:

1. Identify source and destination address ranges.
2. Check for overlapping address spaces.
3. Inspect effective routes.
4. Verify next-hop configuration.
5. Review peering state.
6. Check gateway transit settings.
7. Inspect VPN route propagation.
8. Test the network path.

# 🗁 Load Balancer Issues

Azure Load Balancer distributes network traffic across backend resources.

Common problems:

* Backend health probe failure.
* Incorrect load balancing rule.
* Missing inbound NAT rule.
* NSG restrictions.
* Incorrect backend pool membership.
* Application not listening on the configured port.
* Incorrect frontend configuration.

List load balancers:

```bash
az network lb list \
  --output table
```

Inspect a load balancer:

```bash
az network lb show \
  --resource-group my-resource-group \
  --name my-load-balancer
```

List backend pools:

```bash
az network lb address-pool list \
  --resource-group my-resource-group \
  --lb-name my-load-balancer \
  --output table
```

Troubleshooting:

1. Inspect frontend IP configuration.
2. Verify backend pool membership.
3. Check health probe configuration.
4. Inspect load balancing rules.
5. Verify NSG permissions.
6. Confirm backend application availability.
7. Review relevant metrics and diagnostic logs.

# 🗁 Application Gateway Issues

Azure Application Gateway provides application-level load balancing and optional Web Application Firewall capabilities.

Common problems:

* Unhealthy backend targets.
* Incorrect probe path.
* TLS certificate problems.
* Listener configuration errors.
* Backend HTTP settings mismatch.
* DNS resolution failure.
* WAF rule blocking legitimate requests.
* Incorrect routing rules.

List Application Gateways:

```bash
az network application-gateway list \
  --output table
```

Inspect backend health:

```bash
az network application-gateway show-backend-health \
  --resource-group my-resource-group \
  --name my-app-gateway
```

Troubleshooting:

1. Inspect listener configuration.
2. Check backend pool membership.
3. Review backend health results.
4. Verify health probe path and status codes.
5. Check backend protocol and port.
6. Inspect TLS certificate configuration.
7. Review WAF logs where enabled.
8. Confirm DNS and network connectivity.

# 🗁 Azure Database Issues

Azure database services can experience connectivity, authentication, performance, and availability problems.

Common services:

* Azure SQL Database.
* Azure Database for PostgreSQL.
* Azure Database for MySQL.
* Azure Cosmos DB.

Common problems:

* Database unavailable.
* Connection timeout.
* Firewall restrictions.
* Incorrect credentials.
* Missing database permissions.
* Connection limits.
* High query latency.
* Storage exhaustion.
* Replication or failover problems.

List SQL servers:

```bash
az sql server list \
  --output table
```

List SQL databases:

```bash
az sql db list \
  --resource-group my-resource-group \
  --server my-sql-server \
  --output table
```

Inspect a database:

```bash
az sql db show \
  --resource-group my-resource-group \
  --server my-sql-server \
  --name my-database
```

Troubleshooting:

1. Verify database resource state.
2. Confirm server hostname and port.
3. Check firewall and private endpoint rules.
4. Verify authentication method.
5. Inspect database permissions.
6. Review connection and resource metrics.
7. Analyze slow queries.
8. Inspect database diagnostic logs.
9. Check failover and backup configuration.

# 🗁 Azure App Service Issues

Azure App Service hosts web applications and APIs.

Common problems:

* Application unavailable.
* HTTP 500 errors.
* HTTP 502 or 503 errors.
* Deployment failure.
* Incorrect application settings.
* Startup failure.
* Runtime incompatibility.
* Database connection failure.
* TLS configuration problems.

List App Services:

```bash
az webapp list \
  --output table
```

Inspect an App Service:

```bash
az webapp show \
  --resource-group my-resource-group \
  --name my-web-app
```

Stream application logs:

```bash
az webapp log tail \
  --resource-group my-resource-group \
  --name my-web-app
```

Inspect application settings:

```bash
az webapp config appsettings list \
  --resource-group my-resource-group \
  --name my-web-app
```

Troubleshooting:

1. Check App Service state.
2. Inspect application logs.
3. Review deployment history.
4. Verify runtime and startup configuration.
5. Inspect application settings.
6. Check database connectivity.
7. Review CPU and memory metrics.
8. Verify custom domain and TLS configuration.
9. Use Application Insights for request-level diagnostics.

# 🗁 Azure Functions Issues

Azure Functions can fail because of runtime, trigger, identity, configuration, or resource limitations.

Common problems:

* Function invocation failure.
* Trigger synchronization failure.
* Timeout.
* Missing dependencies.
* Runtime initialization error.
* Storage connection failure.
* Managed identity permission failure.
* Consumption plan limits.

List Function Apps:

```bash
az functionapp list \
  --output table
```

Inspect a Function App:

```bash
az functionapp show \
  --resource-group my-resource-group \
  --name my-function-app
```

Inspect application settings:

```bash
az functionapp config appsettings list \
  --resource-group my-resource-group \
  --name my-function-app
```

Stream logs:

```bash
az webapp log tail \
  --resource-group my-resource-group \
  --name my-function-app
```

Troubleshooting:

1. Verify the Function App state.
2. Check runtime version.
3. Inspect trigger configuration.
4. Verify storage account connectivity.
5. Review execution logs.
6. Check timeout and memory constraints.
7. Inspect managed identity permissions.
8. Verify event source configuration.

# 🗁 Microsoft Entra ID and RBAC Issues

Microsoft Entra ID provides identity and access management for Azure and integrated applications.

Azure RBAC controls access to Azure resources.

Common problems:

* Authentication failure.
* Missing role assignment.
* Incorrect tenant.
* Disabled identity.
* Conditional access failure.
* Managed identity issue.
* Incorrect resource scope.
* Privileged Identity Management activation problem.

Inspect the current account:

```bash
az account show
```

List role assignments:

```bash
az role assignment list \
  --assignee user@example.com \
  --all \
  --output table
```

List role definitions:

```bash
az role definition list \
  --output table
```

Inspect a managed identity:

```bash
az identity show \
  --resource-group my-resource-group \
  --name my-identity
```

Troubleshooting:

1. Identify the principal.
2. Confirm the correct tenant.
3. Inspect authentication logs.
4. Verify the role assignment.
5. Check the role scope.
6. Review inherited permissions.
7. Inspect conditional access policies.
8. Check managed identity configuration.
9. Allow for documented role assignment propagation delays.

# 🗁 Azure Monitor and Log Analytics Issues

Azure Monitor collects metrics, logs, and diagnostic information from Azure resources.

Common problems:

* Missing metrics.
* Missing diagnostic logs.
* Incorrect data collection rules.
* Log Analytics workspace ingestion failure.
* Incorrect query.
* Alert not firing.
* Notification delivery failure.
* Application Insights telemetry missing.

List Log Analytics workspaces:

```bash
az monitor log-analytics workspace list \
  --output table
```

List metric definitions:

```bash
az monitor metrics list-definitions \
  --resource "/subscriptions/SUBSCRIPTION_ID/resourceGroups/my-resource-group/providers/Microsoft.Compute/virtualMachines/my-vm"
```

Query Log Analytics:

```bash
az monitor log-analytics query \
  --workspace WORKSPACE_ID \
  --analytics-query "AzureActivity | take 10" \
  --output table
```

Troubleshooting:

1. Verify the monitored resource.
2. Check diagnostic settings.
3. Inspect data collection rules.
4. Confirm workspace configuration.
5. Verify monitoring agent status where applicable.
6. Inspect query syntax and time range.
7. Review alert conditions.
8. Check action group configuration.
9. Confirm notification delivery.

# 🗁 Azure Resource Health and Service Health

Azure provides different health information for individual resources and platform services.

**Azure Resource Health**

Shows the health status of an individual resource.

Possible states include:

* Available.
* Degraded.
* Unavailable.
* Unknown.

**Azure Service Health**

Provides information about Azure service incidents, planned maintenance, and health advisories relevant to the subscription.

Troubleshooting:

1. Identify the affected resource and region.
2. Inspect Resource Health.
3. Check Service Health events.
4. Determine whether the issue is platform-related.
5. Review affected resources.
6. Follow recommended recovery actions.
7. Monitor service restoration.

# 🗁 Azure Cost and Billing Issues

Unexpected Azure costs can result from oversized resources, storage growth, data transfer, or unused services.

Common causes:

* Running virtual machines.
* Unattached managed disks.
* Old snapshots.
* Oversized database tiers.
* Idle Application Gateways.
* Excessive data transfer.
* Log ingestion growth.
* Unused public IP addresses.
* Unnecessary reserved or provisioned capacity.

Useful services:

* Azure Cost Management.
* Cost Analysis.
* Azure Budgets.
* Azure Advisor.
* Azure pricing tools.

List virtual machines:

```bash
az vm list \
  --show-details \
  --output table
```

List disks:

```bash
az disk list \
  --output table
```

List public IP addresses:

```bash
az network public-ip list \
  --output table
```

Troubleshooting:

1. Identify the billing period.
2. Review service-level cost breakdown.
3. Inspect resource usage.
4. Identify idle and oversized resources.
5. Check storage and data transfer costs.
6. Review monitoring and logging ingestion.
7. Verify resource ownership.
8. Apply approved optimization changes.

# 🗁 Azure Troubleshooting Workflow

Use a consistent diagnostic process to reduce investigation time and avoid unnecessary configuration changes.

```mermaid
flowchart TD
    A[Incident Reported] --> B[Identify Azure Resource]
    B --> C[Check Resource Health]
    C --> D[Inspect Azure Service Health]
    D --> E[Review Azure Monitor Metrics]
    E --> F[Inspect Diagnostic Logs]
    F --> G[Check Identity and Networking]
    G --> H[Identify Root Cause]
    H --> I[Apply Controlled Fix]
    I --> J[Test Application or Resource]
    J --> K{Recovered?}
    K -->|No| L[Continue Investigation]
    L --> E
    K -->|Yes| M[Monitor and Document]
```

Recommended incident practices:

* Record incident start time.
* Identify affected subscription and resource group.
* Record resource identifiers and region.
* Preserve relevant diagnostic logs.
* Review recent configuration changes.
* Check Azure platform health.
* Restore critical service functionality.
* Verify recovery using application-level tests.
* Document root cause and corrective actions.

# 🗁 Azure Troubleshooting Checklist

**Account and administration**

* [ ] Azure CLI is operational.
* [ ] Correct tenant is selected.
* [ ] Correct subscription is selected.
* [ ] Required role assignments are available.
* [ ] Resource group and region are verified.

**Compute and storage**

* [ ] VM state is healthy.
* [ ] Boot diagnostics are reviewed.
* [ ] SSH or RDP connectivity is verified.
* [ ] Managed disks are attached and healthy.
* [ ] Storage capacity is sufficient.
* [ ] Blob Storage access is verified.

**Networking**

* [ ] VNet and subnet configuration is correct.
* [ ] NSG rules permit required traffic.
* [ ] Route tables are correct.
* [ ] VNet peering is healthy.
* [ ] VPN or ExpressRoute connectivity is verified.
* [ ] Private endpoint and DNS configuration are correct.

**Applications and databases**

* [ ] App Service is available.
* [ ] Application logs are reviewed.
* [ ] Database connectivity is verified.
* [ ] Load balancer backend health is checked.
* [ ] Function triggers are operational.

**Identity and monitoring**

* [ ] Microsoft Entra authentication succeeds.
* [ ] Azure RBAC assignments are correct.
* [ ] Managed identities are configured.
* [ ] Azure Monitor metrics are available.
* [ ] Log Analytics ingestion is working.
* [ ] Alerts and action groups are configured.

**Recovery and cost**

* [ ] Resource Health is checked.
* [ ] Service Health events are reviewed.
* [ ] Backups and recovery procedures are verified.
* [ ] Incident actions are documented.
* [ ] Unexpected resource costs are investigated.

# 🗁 Practical Lab: Troubleshoot an Unreachable Azure VM

**Objective:** Diagnose an Azure VM that cannot be accessed through SSH.

**Scenario:**

A Linux virtual machine is running, but administrators cannot connect to it.

**Tasks:**

1. Identify the VM and resource group.
2. Inspect VM instance state.
3. Review boot diagnostics.
4. Check public IP or private connectivity.
5. Inspect NIC and subnet configuration.
6. Review NSG rules.
7. Inspect effective routes.
8. Check operating system SSH service.
9. Use Network Watcher diagnostics.
10. Retest access.

**Expected outcome:**

* The connectivity failure is identified.
* The responsible network or operating system configuration is corrected.
* SSH access is restored.
* Corrective actions are documented.

# 🗁 Practical Lab: Troubleshoot an Azure Storage Authorization Failure

**Objective:** Investigate an application that cannot read a Blob Storage object.

**Scenario:**

An application receives an authorization error when attempting to retrieve a blob.

**Tasks:**

1. Identify the application identity.
2. Confirm the storage account and container.
3. Inspect Azure RBAC assignments.
4. Verify the required data access role.
5. Check storage firewall settings.
6. Inspect private endpoint and DNS configuration.
7. Review diagnostic logs.
8. Apply the minimum required permission change.
9. Test blob retrieval.
10. Document the incident.

**Expected outcome:**

* The missing permission or network restriction is identified.
* The application can read the required blob.
* Unnecessary privileges are not granted.
* The remediation is documented.

# 🗁 Practical Lab: Investigate an Unhealthy Application Gateway Backend

**Objective:** Diagnose backend health failures in Azure Application Gateway.

**Scenario:**

An application gateway reports that its backend targets are unhealthy.

**Tasks:**

1. Identify the Application Gateway.
2. Inspect backend health.
3. Verify backend pool membership.
4. Review health probe configuration.
5. Check backend HTTP settings.
6. Inspect NSG and routing rules.
7. Verify backend application availability.
8. Review relevant logs.
9. Correct the configuration.
10. Confirm backend health recovery.

**Expected outcome:**

* The backend health problem is identified.
* The affected configuration is corrected.
* Backend targets become healthy.
* Application traffic is successfully routed.

# 🗁 Knowledge Check

1. What is the purpose of Azure Monitor?
2. How does Azure Resource Health differ from Azure Service Health?
3. What is the purpose of Network Watcher?
4. How can an administrator inspect effective routes for an Azure NIC?
5. What commonly causes Azure Blob Storage authorization failures?
6. How do Network Security Groups control traffic?
7. Which Azure service provides identity management?
8. How can Application Gateway backend health be investigated?
9. What is the purpose of Log Analytics?
10. Which Azure tools help investigate unexpected cloud spending?

# 🗁 Key Takeaways

* Azure troubleshooting requires understanding compute, networking, storage, identity, and application dependencies.
* Azure CLI and Azure PowerShell provide practical administration interfaces.
* Azure Monitor and Log Analytics provide operational visibility.
* Resource Health and Service Health help distinguish resource-level problems from platform incidents.
* Network Watcher helps diagnose connectivity and routing failures.
* Azure RBAC and Microsoft Entra ID are central to identity and access troubleshooting.
* VM, disk, storage, database, and application services require service-specific diagnostics.
* Application Insights helps investigate application performance and failures.
* Azure Cost Management helps identify unexpected resource spending.
* Structured incident investigation, recovery testing, and documentation improve service reliability.
