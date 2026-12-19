# AWS Troubleshooting

AWS troubleshooting is the systematic process of identifying, diagnosing, and resolving failures across Amazon Web Services infrastructure, networking, storage, databases, security, and application services.

AWS provides monitoring, logging, auditing, and diagnostic tools that help operators investigate incidents and maintain reliable cloud environments.

This document covers common AWS service problems, diagnostic commands, troubleshooting workflows, and practical recovery techniques.

# 🗁 AWS Troubleshooting Architecture

A typical AWS environment contains interconnected services. A failure in one component can affect multiple dependent resources.

```mermaid
flowchart TD
    A[Application] --> B[Load Balancer]
    B --> C[EC2 Instances]
    C --> D[RDS Database]
    C --> E[S3 Storage]
    C --> F[Other AWS Services]
    G[CloudWatch] --> H[Metrics and Alarms]
    I[CloudTrail] --> J[API Activity and Audit]
    K[Systems Manager] --> L[Instance Operations]
    H --> M[Troubleshooting]
    J --> M
    L --> M
```

# 🗁 AWS Troubleshooting Tools

| Tool | Purpose |
|---|---|
| AWS Management Console | Manage and inspect AWS resources |
| AWS CLI | Execute AWS operations from a terminal |
| Amazon CloudWatch | Metrics, logs, dashboards, and alarms |
| AWS CloudTrail | Audit API activity and account changes |
| AWS Config | Track resource configuration and compliance |
| AWS Systems Manager | Manage and troubleshoot instances |
| VPC Flow Logs | Inspect network traffic metadata |
| Reachability Analyzer | Analyze network reachability |
| AWS X-Ray | Trace distributed application requests |
| AWS Trusted Advisor | Identify operational and configuration recommendations |
| AWS Health Dashboard | Review AWS service events and account-specific health |
| IAM Policy Simulator | Evaluate IAM permission behavior |

# 🗁 AWS CLI Configuration Issues

AWS CLI problems often prevent administrators and applications from interacting with AWS services.

Common causes:

* Missing credentials.
* Incorrect access keys.
* Expired temporary credentials.
* Incorrect default region.
* Incorrect output configuration.
* Invalid named profile.
* Missing IAM permissions.
* Network connectivity problems.

Check the CLI version:

```bash
aws --version
```

Configure credentials:

```bash
aws configure
```

List configured profiles:

```bash
aws configure list-profiles
```

Inspect active configuration:

```bash
aws configure list
```

Check the authenticated identity:

```bash
aws sts get-caller-identity
```

Use a specific profile:

```bash
aws s3 ls --profile production
```

Specify a region:

```bash
aws ec2 describe-instances \
  --region ap-southeast-1
```

Troubleshooting sequence:

1. Confirm AWS CLI installation.
2. Identify the active profile.
3. Verify credential availability.
4. Check whether credentials are temporary or permanent.
5. Verify the configured region.
6. Confirm network access to AWS endpoints.
7. Test identity using STS.
8. Inspect permissions if the request is denied.

Do not place access keys directly in shell scripts or source code. Prefer IAM roles, IAM Identity Center, or another supported temporary credential mechanism.

# 🗁 EC2 Instance Issues

Amazon EC2 instances may become unreachable, fail to boot, or experience performance problems.

Common symptoms:

* Instance state is `stopped`.
* Instance remains in `pending`.
* SSH or RDP connections fail.
* Instance status checks fail.
* Application is unavailable.
* CPU utilization is unusually high.
* Disk space is exhausted.
* Instance networking is unavailable.

List instances:

```bash
aws ec2 describe-instances \
  --query "Reservations[].Instances[].[InstanceId,State.Name,InstanceType,PrivateIpAddress,PublicIpAddress]" \
  --output table
```

Check instance status:

```bash
aws ec2 describe-instance-status \
  --instance-ids i-0123456789abcdef0 \
  --include-all-instances
```

Start an instance:

```bash
aws ec2 start-instances \
  --instance-ids i-0123456789abcdef0
```

Stop an instance:

```bash
aws ec2 stop-instances \
  --instance-ids i-0123456789abcdef0
```

Reboot an instance:

```bash
aws ec2 reboot-instances \
  --instance-ids i-0123456789abcdef0
```

Troubleshooting:

1. Check the instance lifecycle state.
2. Inspect system and instance status checks.
3. Verify subnet routing.
4. Inspect security group rules.
5. Check network ACLs.
6. Confirm SSH or RDP configuration.
7. Inspect system logs and console output.
8. Review CPU, memory, and disk metrics.
9. Investigate recent configuration changes.

A reboot may resolve a temporary operating system problem, but it does not automatically fix incorrect network, storage, or IAM configuration.

# 🗁 EC2 SSH and RDP Connectivity

Remote access failures are commonly caused by network restrictions or operating system configuration.

For Linux instances, verify:

* Correct public or private IP address.
* SSH service is running.
* TCP port 22 is reachable.
* Security group allows the source address.
* Network ACL permits the required traffic.
* Route table provides the expected path.
* Key pair and operating system user are correct.

SSH example:

```bash
ssh -i production-key.pem \
  ec2-user@203.0.113.10
```

For Windows instances, verify:

* RDP service is running.
* TCP port 3389 is reachable.
* Security group permits the source address.
* Network routing is correct.
* Administrator credentials are valid.

Use Session Manager when the instance is configured with the required Systems Manager permissions, connectivity, and agent support. It can provide access without exposing SSH or RDP to the public internet.

# 🗁 EC2 Status Check Failures

EC2 provides status checks to identify infrastructure and instance-level problems.

| Status check | Meaning |
|---|---|
| System status check | AWS infrastructure issue affecting the instance |
| Instance status check | Operating system or instance-level problem |
| Attached EBS status check | Attached EBS volume connectivity or performance issue |

Inspect status checks:

```bash
aws ec2 describe-instance-status \
  --instance-ids i-0123456789abcdef0 \
  --include-all-instances
```

Troubleshooting:

**System status failure**

* Review AWS Health events.
* Check for underlying host or infrastructure issues.
* Follow AWS recovery recommendations.
* Consider stop and start or instance recovery when appropriate and supported.

**Instance status failure**

* Inspect operating system logs.
* Check filesystem and disk conditions.
* Investigate boot and kernel errors.
* Use EC2 serial console or recovery procedures where supported.

**EBS status failure**

* Inspect volume state and attachment.
* Review EBS performance metrics.
* Check for volume or infrastructure problems.
* Verify application I/O behavior.

# 🗁 EBS Storage Issues

Amazon Elastic Block Store provides persistent block storage for EC2 instances.

Common problems:

* Volume attachment failure.
* Incorrect device mapping.
* Filesystem corruption.
* Insufficient disk capacity.
* High I/O latency.
* Low IOPS or throughput.
* Volume stuck in an unexpected state.
* Encryption or KMS permission failure.

List volumes:

```bash
aws ec2 describe-volumes \
  --output table
```

Inspect a volume:

```bash
aws ec2 describe-volumes \
  --volume-ids vol-0123456789abcdef0
```

List volume attachments:

```bash
aws ec2 describe-volumes \
  --volume-ids vol-0123456789abcdef0 \
  --query "Volumes[].Attachments[]"
```

Troubleshooting:

1. Verify the volume state.
2. Check availability zone compatibility.
3. Inspect attachment information.
4. Confirm the operating system recognizes the device.
5. Check filesystem health.
6. Inspect free disk space.
7. Review CloudWatch volume metrics.
8. Verify KMS permissions for encrypted volumes.

Inside a Linux instance:

```bash
lsblk
df -h
sudo dmesg | tail -50
```

Before performing filesystem repair or destructive storage operations, establish an appropriate backup or snapshot and follow the recovery procedure for the filesystem.

# 🗁 S3 Access and Storage Issues

Amazon S3 access problems commonly involve IAM permissions, bucket policies, encryption, public access settings, or object ownership.

Common errors:

* `AccessDenied`
* `NoSuchBucket`
* `NoSuchKey`
* `InvalidAccessKeyId`
* `SignatureDoesNotMatch`
* `PermanentRedirect`

List buckets:

```bash
aws s3 ls
```

List bucket objects:

```bash
aws s3 ls s3://example-bucket/
```

Inspect bucket location:

```bash
aws s3api get-bucket-location \
  --bucket example-bucket
```

Inspect bucket policy:

```bash
aws s3api get-bucket-policy \
  --bucket example-bucket
```

Inspect public access block configuration:

```bash
aws s3api get-public-access-block \
  --bucket example-bucket
```

Troubleshooting:

1. Verify bucket and object names.
2. Confirm the bucket region.
3. Check IAM identity permissions.
4. Inspect the bucket policy.
5. Review object ownership and ACL behavior where applicable.
6. Check S3 Block Public Access settings.
7. Verify encryption configuration.
8. Confirm KMS key permissions for encrypted objects.
9. Review CloudTrail data events if they are enabled for the relevant S3 resources.

A successful `aws s3 ls` does not prove that the identity can read, write, or delete every object in the bucket.

# 🗁 RDS Database Issues

Amazon Relational Database Service manages relational database engines such as PostgreSQL, MySQL, MariaDB, Oracle, and SQL Server.

Common problems:

* Database connection failure.
* Incorrect credentials.
* Security group restrictions.
* Database unavailable.
* Storage exhaustion.
* High CPU utilization.
* Connection limit reached.
* Slow queries.
* Failover or replication problems.

List database instances:

```bash
aws rds describe-db-instances \
  --query "DBInstances[].[DBInstanceIdentifier,DBInstanceStatus,Engine,Endpoint.Address,AllocatedStorage]" \
  --output table
```

Inspect a database instance:

```bash
aws rds describe-db-instances \
  --db-instance-identifier production-db
```

Check recent events:

```bash
aws rds describe-events \
  --source-type db-instance \
  --source-identifier production-db \
  --duration 60
```

Troubleshooting:

1. Verify the database instance status.
2. Confirm endpoint and port.
3. Check VPC and subnet configuration.
4. Inspect security group inbound rules.
5. Verify database credentials.
6. Review connection limits.
7. Inspect CloudWatch metrics.
8. Check database logs.
9. Review storage and backup status.
10. Investigate failover and replication events.

# 🗁 VPC and Networking Issues

Amazon Virtual Private Cloud provides isolated networking for AWS resources.

Common network failures:

* Incorrect route table.
* Missing internet gateway.
* Missing NAT gateway.
* Security group restrictions.
* Network ACL restrictions.
* Incorrect subnet association.
* VPC peering route problems.
* Transit Gateway routing issues.
* DNS resolution failure.
* VPN connectivity problems.

List VPCs:

```bash
aws ec2 describe-vpcs \
  --output table
```

List subnets:

```bash
aws ec2 describe-subnets \
  --output table
```

List route tables:

```bash
aws ec2 describe-route-tables \
  --output table
```

List security groups:

```bash
aws ec2 describe-security-groups \
  --output table
```

Inspect network interfaces:

```bash
aws ec2 describe-network-interfaces \
  --output table
```

Troubleshooting sequence:

1. Identify source and destination resources.
2. Confirm both resources' VPC and subnet.
3. Inspect route table associations.
4. Check security group rules.
5. Check network ACL rules.
6. Verify gateway and NAT configuration.
7. Inspect DNS settings.
8. Use VPC Flow Logs to investigate traffic.
9. Use Reachability Analyzer to evaluate supported network paths.

# 🗁 Security Group Issues

Security groups act as stateful virtual firewalls for supported AWS network interfaces.

Common problems:

* Missing inbound rule.
* Missing outbound rule.
* Incorrect protocol.
* Incorrect port range.
* Incorrect source CIDR.
* Incorrect referenced security group.
* Unexpected rule modification.

List security groups:

```bash
aws ec2 describe-security-groups \
  --group-ids sg-0123456789abcdef0
```

Example inbound rule:

```bash
aws ec2 authorize-security-group-ingress \
  --group-id sg-0123456789abcdef0 \
  --protocol tcp \
  --port 443 \
  --cidr 203.0.113.0/24
```

Troubleshooting:

1. Identify the service port.
2. Determine the source of traffic.
3. Inspect inbound rules.
4. Inspect outbound rules.
5. Verify the attached security group.
6. Confirm the destination service is listening.
7. Test connectivity again.

Avoid opening administrative ports to unrestricted internet access. Use restricted source ranges or managed access solutions.

# 🗁 Network ACL Issues

Network ACLs are stateless subnet-level traffic filters.

Unlike security groups, network ACLs require appropriate inbound and outbound rules for traffic, including return traffic.

Common problems:

* Missing inbound rule.
* Missing outbound rule.
* Incorrect rule ordering.
* Ephemeral port range blocked.
* Incorrect subnet association.

Inspect network ACLs:

```bash
aws ec2 describe-network-acls \
  --filters Name=vpc-id,Values=vpc-0123456789abcdef0
```

Troubleshooting:

1. Identify the source and destination subnet.
2. Check the associated network ACL.
3. Review inbound rules.
4. Review outbound rules.
5. Verify rule numbers and evaluation order.
6. Check return traffic and ephemeral ports.
7. Retest connectivity.

# 🗁 Application Load Balancer Issues

Elastic Load Balancing distributes incoming application traffic across registered targets.

Common problems:

* Targets are unhealthy.
* Health check path is incorrect.
* Backend port is unavailable.
* Security groups block traffic.
* Listener rules are incorrect.
* TLS certificate configuration is invalid.
* Target group configuration is incorrect.

List load balancers:

```bash
aws elbv2 describe-load-balancers \
  --output table
```

List target groups:

```bash
aws elbv2 describe-target-groups \
  --output table
```

Inspect target health:

```bash
aws elbv2 describe-target-health \
  --target-group-arn TARGET_GROUP_ARN
```

Troubleshooting:

1. Inspect load balancer state.
2. Check listener configuration.
3. Verify target group settings.
4. Inspect target health status and reason codes.
5. Confirm health check path and port.
6. Verify backend application availability.
7. Inspect security group relationships.
8. Review load balancer access logs where enabled.

# 🗁 IAM Permission Issues

AWS IAM controls access to AWS services and resources.

Common problems:

* `AccessDenied`
* Missing action permission.
* Incorrect resource ARN.
* Role assumption failure.
* Invalid trust policy.
* Expired temporary credentials.
* Explicit deny in an applicable policy.
* Service Control Policy restrictions.
* Permissions boundary restrictions.

Check the active identity:

```bash
aws sts get-caller-identity
```

List attached user policies:

```bash
aws iam list-attached-user-policies \
  --user-name example-user
```

List role policies:

```bash
aws iam list-attached-role-policies \
  --role-name example-role
```

Inspect role trust configuration:

```bash
aws iam get-role \
  --role-name example-role
```

Simulate permissions:

```bash
aws iam simulate-principal-policy \
  --policy-source-arn arn:aws:iam::123456789012:role/example-role \
  --action-names s3:GetObject \
  --resource-arns arn:aws:s3:::example-bucket/example.txt
```

Troubleshooting:

1. Identify the effective principal.
2. Identify the denied API action.
3. Inspect identity and resource policies.
4. Check trust relationships.
5. Review permission boundaries.
6. Check session policies and organization restrictions.
7. Inspect CloudTrail events.
8. Apply the smallest necessary permission change.

# 🗁 Lambda Function Issues

AWS Lambda executes application code in response to events.

Common problems:

* Function invocation failure.
* Runtime initialization error.
* Timeout.
* Memory exhaustion.
* Missing dependencies.
* Incorrect execution role.
* Concurrency throttling.
* Trigger configuration failure.
* Network connectivity failure.

List functions:

```bash
aws lambda list-functions
```

Inspect function configuration:

```bash
aws lambda get-function-configuration \
  --function-name my-function
```

Invoke a function:

```bash
aws lambda invoke \
  --function-name my-function \
  --payload '{"message":"test"}' \
  response.json
```

Inspect logs:

```bash
aws logs tail \
  /aws/lambda/my-function \
  --follow
```

Inspect reserved concurrency:

```bash
aws lambda get-function-concurrency \
  --function-name my-function
```

Troubleshooting:

1. Check function state and runtime.
2. Inspect execution logs.
3. Verify handler and dependencies.
4. Review timeout and memory configuration.
5. Check execution role permissions.
6. Inspect event source configuration.
7. Review concurrency and throttling metrics.
8. Verify VPC networking if configured.

# 🗁 CloudWatch Monitoring Issues

Amazon CloudWatch collects metrics, logs, and events from AWS resources and applications.

Common problems:

* Missing metrics.
* Missing logs.
* Incorrect metric dimensions.
* Agent not running.
* Log group not receiving events.
* Incorrect alarm threshold.
* Alarm notification failure.
* Dashboard displaying unexpected values.

List alarms:

```bash
aws cloudwatch describe-alarms
```

Inspect metric data:

```bash
aws cloudwatch get-metric-statistics \
  --namespace AWS/EC2 \
  --metric-name CPUUtilization \
  --dimensions Name=InstanceId,Value=i-0123456789abcdef0 \
  --start-time 2026-11-30T00:00:00Z \
  --end-time 2026-11-30T01:00:00Z \
  --period 300 \
  --statistics Average
```

List log groups:

```bash
aws logs describe-log-groups
```

Inspect recent log streams:

```bash
aws logs describe-log-streams \
  --log-group-name /aws/lambda/my-function \
  --order-by LastEventTime \
  --descending
```

Troubleshooting:

1. Confirm the resource publishes the expected metric.
2. Verify namespace and metric dimensions.
3. Check the CloudWatch agent where applicable.
4. Inspect log group and stream configuration.
5. Verify the publishing identity's permissions.
6. Review alarm evaluation settings.
7. Check SNS topic subscriptions and delivery.
8. Confirm the dashboard uses the correct metric and period.

# 🗁 CloudTrail Audit Issues

AWS CloudTrail records supported AWS account activity and API events.

Common problems:

* Unexpected resource modification.
* Unauthorized API calls.
* Failed role assumptions.
* Unexpected access key usage.
* Missing expected events.
* Unrecognized principal activity.

Describe trails:

```bash
aws cloudtrail describe-trails
```

Check recent events:

```bash
aws cloudtrail lookup-events \
  --max-results 20
```

Filter by event name:

```bash
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=RunInstances
```

Troubleshooting:

1. Identify the affected resource.
2. Record the approximate event time.
3. Search for relevant API activity.
4. Inspect principal and source information.
5. Review request parameters and response details.
6. Correlate the event with CloudWatch logs.
7. Determine whether the change was expected.
8. Document corrective actions.

CloudTrail event availability depends on event type, trail configuration, and data-event settings. Do not assume every data access operation is recorded automatically.

# 🗁 Route 53 DNS Issues

Amazon Route 53 provides DNS hosting, routing policies, and health checks.

Common problems:

* Incorrect DNS record.
* Incorrect hosted zone.
* Incorrect record type.
* DNS propagation or caching delay.
* Health check failure.
* Incorrect alias configuration.
* Domain delegation problem.
* Resolver configuration issue.

List hosted zones:

```bash
aws route53 list-hosted-zones
```

List records:

```bash
aws route53 list-resource-record-sets \
  --hosted-zone-id Z123456789EXAMPLE
```

Inspect health checks:

```bash
aws route53 list-health-checks
```

Troubleshooting:

1. Identify the domain and hosted zone.
2. Verify authoritative name servers.
3. Inspect the record name and type.
4. Check record values and routing policy.
5. Test DNS resolution.
6. Review TTL and resolver caching.
7. Inspect health check status.
8. Verify domain registrar delegation.

# 🗁 AWS Cost and Billing Issues

Unexpected AWS charges can result from resource usage, data transfer, storage growth, or forgotten resources.

Common causes:

* Running EC2 instances.
* Unattached EBS volumes.
* Old snapshots.
* NAT Gateway processing and hourly charges.
* Data transfer.
* Idle load balancers.
* Oversized database instances.
* S3 storage growth.
* Excessive CloudWatch log ingestion.
* Unused Elastic IP addresses.

Useful services:

* AWS Cost Explorer.
* AWS Budgets.
* AWS Cost and Usage Reports.
* AWS Billing Console.
* AWS Trusted Advisor.

List EC2 instances:

```bash
aws ec2 describe-instances \
  --output table
```

List unattached EBS volumes:

```bash
aws ec2 describe-volumes \
  --filters Name=status,Values=available \
  --output table
```

List snapshots owned by the account:

```bash
aws ec2 describe-snapshots \
  --owner-ids self \
  --output table
```

Troubleshooting:

1. Identify the unexpected charge and billing period.
2. Inspect service-level cost breakdowns.
3. Locate resources contributing to usage.
4. Check resource ownership and environment.
5. Review data transfer and storage consumption.
6. Identify unused or oversized resources.
7. Confirm retention and backup requirements.
8. Apply approved cost optimization changes.

Never delete snapshots, backups, or production resources solely because they appear unused. Verify ownership and recovery requirements first.

# 🗁 AWS Service Health Issues

AWS service events can affect infrastructure even when customer configuration is correct.

Possible symptoms:

* Service API errors.
* Regional resource creation failures.
* Network connectivity degradation.
* Database failover.
* EC2 infrastructure events.
* Delayed service operations.

Useful sources:

* AWS Health Dashboard.
* AWS Personal Health Dashboard.
* AWS Service Health Dashboard.
* AWS Health API.

Troubleshooting:

1. Identify the affected AWS service and region.
2. Check AWS Health events.
3. Determine whether the event is account-specific or service-wide.
4. Identify affected resources.
5. Follow the provider's recommended actions.
6. Activate documented resilience or recovery procedures.
7. Monitor service restoration.

# 🗁 AWS Troubleshooting Workflow

A consistent incident workflow helps reduce investigation time and prevent unnecessary configuration changes.

```mermaid
flowchart TD
    A[Incident Reported] --> B[Identify Affected AWS Service]
    B --> C[Check AWS Health]
    C --> D[Inspect CloudWatch Metrics]
    D --> E[Review CloudTrail Events]
    E --> F[Inspect Resource Configuration]
    F --> G[Check IAM and Networking]
    G --> H[Identify Root Cause]
    H --> I[Apply Controlled Fix]
    I --> J[Test Service]
    J --> K{Service Recovered?}
    K -->|No| L[Continue Investigation]
    L --> D
    K -->|Yes| M[Monitor and Document]
```

Recommended incident practices:

* Record incident start time.
* Identify affected resources and regions.
* Preserve relevant logs and event information.
* Establish a baseline of expected behavior.
* Check recent configuration changes.
* Prioritize service restoration.
* Avoid unrelated changes during an incident.
* Verify recovery using application-level tests.
* Document root cause and prevention measures.

# 🗁 AWS Troubleshooting Checklist

**Account and CLI**

* [ ] AWS CLI is installed and operational.
* [ ] Correct account and profile are selected.
* [ ] Correct region is selected.
* [ ] Credentials are valid.
* [ ] Effective identity is verified.

**Compute and storage**

* [ ] EC2 instance state is correct.
* [ ] EC2 status checks pass.
* [ ] SSH or RDP connectivity is verified.
* [ ] EBS volumes are attached and healthy.
* [ ] Storage capacity is sufficient.
* [ ] S3 permissions and encryption are correct.

**Networking**

* [ ] VPC and subnet configuration is correct.
* [ ] Route tables are correct.
* [ ] Security groups permit required traffic.
* [ ] Network ACL rules are correct.
* [ ] Gateways and endpoints are available.
* [ ] DNS resolution works.

**Application and database**

* [ ] RDS instance is available.
* [ ] Database connectivity is verified.
* [ ] Load balancer targets are healthy.
* [ ] Lambda invocations succeed.
* [ ] Application dependencies are available.

**Security and monitoring**

* [ ] IAM permissions are correct.
* [ ] CloudTrail events are reviewed.
* [ ] CloudWatch metrics are available.
* [ ] Logs are being collected.
* [ ] Critical alarms are configured.
* [ ] AWS Health events are checked.

**Recovery and cost**

* [ ] Backups and recovery procedures are verified.
* [ ] Incident actions are documented.
* [ ] Service recovery is tested.
* [ ] Unexpected resource costs are investigated.

# 🗁 Practical Lab: Troubleshoot an Unreachable EC2 Instance

**Objective:** Diagnose an EC2 instance that cannot be accessed through SSH.

**Scenario:**

A Linux EC2 instance is running, but administrators cannot connect to it using SSH.

**Tasks:**

1. Identify the instance ID and region.
2. Inspect instance state.
3. Check system and instance status checks.
4. Confirm public IP or private connectivity.
5. Inspect subnet route table.
6. Review security group inbound rules.
7. Check network ACL rules.
8. Verify SSH service and operating system configuration.
9. Inspect instance system logs.
10. Test access using the approved recovery method.

**Expected outcome:**

* The source of the connectivity failure is identified.
* The required network or operating system configuration is corrected.
* SSH access is restored.
* The corrective action is documented.

# 🗁 Practical Lab: Troubleshoot an S3 Access Denied Error

**Objective:** Diagnose an application that cannot read an S3 object.

**Scenario:**

An application receives `AccessDenied` when attempting to retrieve an object from an S3 bucket.

**Tasks:**

1. Identify the application identity.
2. Check the active AWS caller identity.
3. Identify the bucket and object.
4. Inspect identity-based permissions.
5. Inspect the bucket policy.
6. Check applicable organization restrictions.
7. Verify object encryption and KMS permissions.
8. Inspect relevant CloudTrail events.
9. Apply the minimum required permission change.
10. Test object retrieval.

**Expected outcome:**

* The missing or conflicting permission is identified.
* The application can retrieve the required object.
* Unnecessary access is not granted.
* The incident is documented.

# 🗁 Practical Lab: Diagnose an Unhealthy Load Balancer Target

**Objective:** Investigate an application target that fails its load balancer health checks.

**Scenario:**

An Application Load Balancer reports that one or more registered targets are unhealthy.

**Tasks:**

1. Identify the load balancer.
2. Identify its target group.
3. Inspect target health and reason codes.
4. Verify the backend application process.
5. Check the health check path and port.
6. Inspect instance security groups.
7. Review application logs.
8. Correct the application or network configuration.
9. Verify target health recovery.
10. Test the application through the load balancer.

**Expected outcome:**

* The health check failure is diagnosed.
* The target becomes healthy.
* Application traffic is successfully routed.
* The corrective action is recorded.

# 🗁 Knowledge Check

1. What is the purpose of AWS CloudWatch?
2. How does CloudTrail help investigate unexpected AWS changes?
3. What is the difference between EC2 system and instance status checks?
4. Which AWS service provides persistent block storage for EC2?
5. What commonly causes an S3 `AccessDenied` error?
6. How do security groups differ from network ACLs?
7. What information does `aws sts get-caller-identity` provide?
8. How can an administrator investigate unhealthy load balancer targets?
9. Why should an AWS region be checked during troubleshooting?
10. Which tools can help identify unexpected AWS resource costs?

# 🗁 Key Takeaways

* AWS troubleshooting requires understanding service dependencies and resource configuration.
* AWS CLI provides a practical interface for inspecting and managing resources.
* CloudWatch supports metrics, logs, alarms, and operational visibility.
* CloudTrail helps investigate API activity and account changes.
* EC2, EBS, S3, RDS, VPC, and Lambda each have distinct troubleshooting requirements.
* Security groups and network ACLs must be evaluated together when investigating connectivity.
* IAM permission failures require identifying the principal, action, resource, and applicable policies.
* AWS Health events help distinguish provider-side incidents from customer configuration problems.
* Cost investigation should include resource usage, storage, and data transfer.
* Documented recovery procedures and post-incident reviews improve operational reliability.
