# AWS CloudTrail

AWS CloudTrail is an AWS service that records and provides visibility into activities performed within an AWS account.

It captures API activity and account events, helping organizations understand:

* Who performed an action.
* Which AWS service or resource was accessed.
* When the activity occurred.
* Where the request originated.
* Which API operation was performed.
* Whether the operation succeeded or failed.

CloudTrail is primarily used for auditing, security investigations, governance, compliance, and operational troubleshooting.

For example, if an IAM user deletes an S3 bucket, CloudTrail can record the API request and provide information about the identity that performed the operation.

# 🗁 Learning Objectives

By the end of this document, you should understand:

* What AWS CloudTrail is and how it works.
* CloudTrail events and event categories.
* Management events and data events.
* CloudTrail Event History.
* Trails and event delivery.
* CloudTrail Lake.
* CloudTrail integration with Amazon S3 and CloudWatch Logs.
* Event filtering and investigation.
* Security auditing and compliance use cases.
* CloudTrail best practices and troubleshooting.

# 🗁 What Is AWS CloudTrail?

AWS CloudTrail is an auditing and governance service that records activity across AWS environments.

It provides a history of actions performed through:

* AWS Management Console.
* AWS Command Line Interface (CLI).
* AWS SDKs.
* AWS service integrations.
* Other supported AWS API clients.

CloudTrail records API activity as events.

Example:

An administrator executes:

```bash
aws s3api delete-bucket \
  --bucket company-production-data
```

CloudTrail can record an event containing information such as:

```text
Event Name: DeleteBucket
Event Source: s3.amazonaws.com
Username: admin-user
Event Time: 2026-11-30T10:30:00Z
AWS Region: ap-southeast-1
Source IP: 203.0.113.10
Resource: company-production-data
```

The actual event structure and available fields depend on the API operation and event context.

# 🗁 Why CloudTrail Is Important

CloudTrail provides an audit record of activity within an AWS environment.

Important use cases include:

| Use case | Description |
|---|---|
| Security auditing | Identify actions performed by identities |
| Incident investigation | Reconstruct activity during security incidents |
| Compliance | Maintain audit records for regulatory requirements |
| Access monitoring | Track changes to IAM permissions |
| Resource tracking | Identify who created, modified, or deleted resources |
| Operational troubleshooting | Investigate unexpected infrastructure changes |
| Governance | Monitor administrative activity |
| Threat detection | Provide activity data for security analysis |

CloudTrail answers an important security question:

**Who did what, when, and through which AWS API?**

# 🗁 CloudTrail Architecture

CloudTrail captures supported AWS activity and makes event records available through different delivery and analysis mechanisms.

```mermaid
flowchart TD
    A["AWS Console"] --> D["AWS API Activity"]
    B["AWS CLI"] --> D
    C["AWS SDKs"] --> D
    D --> E["AWS CloudTrail"]
    E --> F["Event History"]
    E --> G["CloudTrail Trail"]
    G --> H["Amazon S3"]
    G --> I["CloudWatch Logs"]
    E --> J["CloudTrail Lake"]
    H --> K["Audit and Investigation"]
    I --> L["CloudWatch Monitoring"]
    J --> M["SQL Event Analysis"]
```

CloudTrail Event History, trails, and CloudTrail Lake provide different ways to access and analyze recorded activity.

# 🗁 CloudTrail Events

An event is a record of an activity that occurred in an AWS account.

CloudTrail events contain information about API requests and supported account activities.

Common event fields include:

| Field | Description |
|---|---|
| eventTime | Time the event occurred |
| eventSource | AWS service that received the request |
| eventName | API operation name |
| awsRegion | AWS Region associated with the event |
| sourceIPAddress | Source IP address |
| userAgent | Client or application making the request |
| userIdentity | Identity associated with the request |
| requestParameters | Parameters supplied to the API |
| responseElements | Response information, when recorded |
| errorCode | Error code for failed requests |
| errorMessage | Error details, when available |
| resources | Resources associated with the event |

Example CloudTrail event:

```json
{
  "eventVersion": "1.09",
  "eventTime": "2026-11-30T10:30:00Z",
  "eventSource": "s3.amazonaws.com",
  "eventName": "DeleteBucket",
  "awsRegion": "ap-southeast-1",
  "sourceIPAddress": "203.0.113.10",
  "userAgent": "aws-cli/2.x",
  "userIdentity": {
    "type": "IAMUser",
    "userName": "admin-user"
  },
  "requestParameters": {
    "bucketName": "company-production-data"
  }
}
```

This is an illustrative event structure. Actual CloudTrail records may contain additional fields, different identity structures, and service-specific request information.

# 🗁 Event Categories

CloudTrail events are broadly organized into three categories:

* Management events.
* Data events.
* Network activity events.

Each category records a different type of activity.

# 🗁 Management Events

Management events record control-plane operations performed on AWS resources.

These operations generally involve creating, modifying, configuring, or deleting resources.

Examples:

* Creating an EC2 instance.
* Deleting an S3 bucket.
* Creating an IAM user.
* Modifying an IAM policy.
* Updating a security group.
* Changing an RDS configuration.
* Creating a VPC.

Management events are commonly divided into:

**Read events**

Operations that retrieve information or describe resources.

Examples:

```text
DescribeInstances
GetBucketPolicy
ListUsers
DescribeSecurityGroups
```

**Write events**

Operations that create, modify, or delete resources.

Examples:

```text
RunInstances
DeleteBucket
CreateUser
PutBucketPolicy
AuthorizeSecurityGroupIngress
```

Read and write event selectors allow administrators to control which management events a trail records.

Management events are enabled for Event History by default, with the ability to view the most recent 90 days of management events in a Region.

# 🗁 Data Events

Data events record activity performed on or within supported resources.

Unlike management events, data events are not logged by default in trails. They must be explicitly configured.

Examples include:

* Reading an S3 object.
* Uploading an S3 object.
* Deleting an S3 object.
* Invoking a Lambda function.
* Accessing supported DynamoDB data resources.

Example S3 data event operations:

```text
GetObject
PutObject
DeleteObject
```

Example Lambda data event:

```text
Invoke
```

Data events are particularly important for investigating access to sensitive application data.

For example, an organization may want to know which identity downloaded a confidential S3 object.

# 🗁 Network Activity Events

Network activity events provide visibility into supported network-related API activity, including certain requests made through VPC endpoints.

They can help organizations investigate network access patterns and identify activity associated with endpoint policies.

Network activity events have specific configuration and service-support requirements.

They are distinct from traditional management and data events.

# 🗁 Management Events vs Data Events

| Feature | Management Events | Data Events |
|---|---|---|
| Purpose | Track control-plane activity | Track supported data-plane activity |
| Examples | CreateBucket, RunInstances | GetObject, PutObject |
| Default trail logging | Commonly enabled for management activity | Must be explicitly configured |
| Event volume | Often lower | Can be significantly higher |
| Typical use | Infrastructure auditing | Data access auditing |
| Cost considerations | Depends on delivery and configuration | Additional event logging charges may apply |

Choosing appropriate event categories is important for balancing audit coverage, operational requirements, and cost.

# 🗁 CloudTrail Event History

CloudTrail Event History provides a searchable view of recent management events in an AWS Region.

It is available through the AWS Management Console and AWS CLI.

Event History is useful for quickly investigating recent account activity without creating a trail.

Important characteristics:

* Displays the last 90 days of management events.
* Provides Region-specific event history.
* Supports searching and filtering.
* Does not require a trail for its basic Event History functionality.
* Does not provide a complete long-term audit archive.
* Does not include data events in the standard Event History view.

For long-term retention and broader event collection, configure a trail or CloudTrail Lake event data store.

# 🗁 Viewing Event History

List recent events:

```bash
aws cloudtrail lookup-events
```

Retrieve events for a specific API operation:

```bash
aws cloudtrail lookup-events \
  --lookup-attributes \
  AttributeKey=EventName,AttributeValue=CreateUser
```

Search for events associated with a username:

```bash
aws cloudtrail lookup-events \
  --lookup-attributes \
  AttributeKey=Username,AttributeValue=admin-user
```

Search by event source:

```bash
aws cloudtrail lookup-events \
  --lookup-attributes \
  AttributeKey=EventSource,AttributeValue=iam.amazonaws.com
```

Retrieve a limited number of events:

```bash
aws cloudtrail lookup-events \
  --max-results 20
```

The `lookup-events` operation supports one lookup attribute per request. Use pagination when retrieving additional results.

# 🗁 CloudTrail Trails

A trail is a configuration that enables CloudTrail to deliver recorded events to one or more supported destinations.

A trail can deliver events to:

* Amazon S3.
* CloudWatch Logs.
* Amazon EventBridge through the event delivery architecture.

A trail is commonly used to maintain a long-term audit record.

Trails can be configured to collect:

* Management events.
* Data events.
* Network activity events.
* Insights events, when enabled and supported.

A trail can be configured for one AWS Region or multiple Regions.

# 🗁 Single-Region and Multi-Region Trails

**Single-Region trail**

A single-Region trail records events for the Region in which it is configured.

It is useful when monitoring a specific regional workload.

**Multi-Region trail**

A multi-Region trail records supported events across all enabled Regions in the AWS account.

It helps provide centralized auditing for environments that operate in multiple Regions.

Architecture:

```mermaid
flowchart TD
    A["AWS Account"] --> B["Region A"]
    A --> C["Region B"]
    A --> D["Region C"]
    B --> E["Multi-Region Trail"]
    C --> E
    D --> E
    E --> F["Central S3 Audit Bucket"]
```

For most production environments, a multi-Region trail is a useful foundation for account-wide auditing.

# 🗁 Organization Trails

AWS Organizations supports organization trails.

An organization trail can collect CloudTrail events across accounts within an organization.

This is useful for centralized security and compliance management.

Example architecture:

```mermaid
flowchart TD
    A["AWS Organization"] --> B["Management Account"]
    A --> C["Production Account"]
    A --> D["Development Account"]
    A --> E["Security Account"]
    B --> F["Organization Trail"]
    C --> F
    D --> F
    E --> F
    F --> G["Central Audit S3 Bucket"]
```

Organization trails help standardize event collection across multiple AWS accounts.

Important considerations:

* The trail must be created by an appropriately authorized account.
* The organization must have the required trusted access and permissions.
* Member accounts cannot independently change organization-wide trail configuration.
* The destination bucket must allow the required CloudTrail delivery permissions.

# 🗁 Creating an S3 Bucket for CloudTrail

CloudTrail can deliver trail files to an Amazon S3 bucket.

Create a bucket:

```bash
aws s3api create-bucket \
  --bucket company-cloudtrail-audit-logs \
  --region ap-southeast-1 \
  --create-bucket-configuration LocationConstraint=ap-southeast-1
```

For the `us-east-1` Region, omit the `--create-bucket-configuration` option.

Enable bucket versioning:

```bash
aws s3api put-bucket-versioning \
  --bucket company-cloudtrail-audit-logs \
  --versioning-configuration Status=Enabled
```

Enable default encryption:

```bash
aws s3api put-bucket-encryption \
  --bucket company-cloudtrail-audit-logs \
  --server-side-encryption-configuration '{
    "Rules": [
      {
        "ApplyServerSideEncryptionByDefault": {
          "SSEAlgorithm": "AES256"
        }
      }
    ]
  }'
```

In production, configure the bucket policy to allow CloudTrail to deliver logs and restrict access to authorized audit identities.

# 🗁 Creating a CloudTrail Trail

Create a multi-Region trail:

```bash
aws cloudtrail create-trail \
  --name OrganizationAuditTrail \
  --s3-bucket-name company-cloudtrail-audit-logs \
  --is-multi-region-trail
```

Start logging:

```bash
aws cloudtrail start-logging \
  --name OrganizationAuditTrail
```

Check trail status:

```bash
aws cloudtrail get-trail-status \
  --name OrganizationAuditTrail
```

List configured trails:

```bash
aws cloudtrail describe-trails
```

Stop logging:

```bash
aws cloudtrail stop-logging \
  --name OrganizationAuditTrail
```

Stopping logging does not delete the trail or previously delivered files.

# 🗁 Configuring Management Event Selectors

Event selectors define which events a trail records.

For example, configure a trail to record management read and write events:

```bash
aws cloudtrail put-event-selectors \
  --trail-name OrganizationAuditTrail \
  --event-selectors '[
    {
      "ReadWriteType": "All",
      "IncludeManagementEvents": true
    }
  ]'
```

To record only write management events:

```bash
aws cloudtrail put-event-selectors \
  --trail-name OrganizationAuditTrail \
  --event-selectors '[
    {
      "ReadWriteType": "WriteOnly",
      "IncludeManagementEvents": true
    }
  ]'
```

This helps reduce unnecessary event collection when the audit requirement focuses on resource changes.

# 🗁 Configuring S3 Data Events

To record S3 object-level activity, configure data event selectors.

Example:

```bash
aws cloudtrail put-event-selectors \
  --trail-name OrganizationAuditTrail \
  --advanced-event-selectors '[
    {
      "Name": "S3 Object Activity",
      "FieldSelectors": [
        {
          "Field": "eventCategory",
          "Equals": ["Data"]
        },
        {
          "Field": "resources.type",
          "Equals": ["AWS::S3::Object"]
        },
        {
          "Field": "resources.ARN",
          "StartsWith": [
            "arn:aws:s3:::company-production-data/"
          ]
        }
      ]
    }
  ]'
```

This selector targets S3 object data events for the specified bucket prefix.

Advanced event selectors provide more flexible filtering than basic event selectors.

Be careful when changing selectors: the command replaces the trail's existing event selector configuration. Preserve any existing selectors that must remain enabled.

# 🗁 CloudTrail Log File Structure

CloudTrail delivers log files to Amazon S3 using an organized object-key structure.

A typical structure looks like:

```text
company-cloudtrail-audit-logs/
└── AWSLogs/
    └── 111122223333/
        └── CloudTrail/
            └── ap-southeast-1/
                └── 2026/
                    └── 11/
                        └── 30/
                            └── log-file.json.gz
```

For organization trails, the S3 path also includes organization-related prefixes.

CloudTrail log files contain JSON records representing captured events.

These files can be analyzed using:

* Amazon Athena.
* CloudTrail Lake.
* Amazon OpenSearch Service.
* SIEM platforms.
* Supported security analytics tools.

# 🗁 CloudTrail Log File Integrity Validation

CloudTrail supports log file integrity validation.

It helps determine whether delivered CloudTrail log files have been modified or deleted after delivery.

The feature uses cryptographic hashes and digitally signed digest files.

When enabled, CloudTrail periodically delivers digest files that contain references and integrity information for log files.

This supports audit requirements where log integrity must be verifiable.

Enable validation when creating a trail:

```bash
aws cloudtrail create-trail \
  --name OrganizationAuditTrail \
  --s3-bucket-name company-cloudtrail-audit-logs \
  --is-multi-region-trail \
  --enable-log-file-validation
```

Enable validation on an existing trail:

```bash
aws cloudtrail update-trail \
  --name OrganizationAuditTrail \
  --enable-log-file-validation
```

Check validation status:

```bash
aws cloudtrail describe-trails \
  --trail-name-list OrganizationAuditTrail
```

Validation can be performed using the CloudTrail digest validation command:

```bash
aws cloudtrail validate-logs \
  --trail-arn arn:aws:cloudtrail:ap-southeast-1:111122223333:trail/OrganizationAuditTrail \
  --start-time 2026-11-30T00:00:00Z \
  --end-time 2026-11-30T23:59:59Z
```

Log file integrity validation does not prevent deletion or modification. It provides evidence that can help detect such changes.

For stronger protection, combine it with restrictive bucket policies, versioning, retention controls, and S3 Object Lock where appropriate.

# 🗁 CloudTrail and CloudWatch Logs

CloudTrail can deliver trail events to CloudWatch Logs.

This makes it possible to monitor account activity using CloudWatch monitoring and analysis capabilities.

Typical architecture:

```mermaid
flowchart TD
    A["AWS Account Activity"] --> B["CloudTrail"]
    B --> C["CloudWatch Logs"]
    C --> D["Log Groups"]
    D --> E["Metric Filters"]
    E --> F["CloudWatch Alarms"]
    F --> G["SNS Notifications"]
```

For example, an organization may want to receive an alert when someone attempts to modify an IAM policy.

CloudTrail records the API event, CloudWatch Logs receives the event, and a metric filter can identify matching activity.

The resulting metric can trigger an alarm.

# 🗁 Configuring CloudWatch Logs Integration

A trail can be configured to deliver events to a CloudWatch Logs log group.

The trail requires an IAM role that permits CloudTrail to publish events to the selected log group.

Example structure:

```text
CloudTrail Trail
    |
    v
CloudWatch Logs Log Group
    |
    v
Log Streams
    |
    v
Metric Filters and Queries
```

Configure the destination through the AWS Console or the CloudTrail API.

The IAM role must trust the CloudTrail service and allow the necessary CloudWatch Logs delivery actions.

# 🗁 CloudTrail and Amazon EventBridge

CloudTrail events are also available through Amazon EventBridge.

EventBridge can match selected events and route them to targets such as:

* AWS Lambda.
* Amazon SNS.
* Amazon SQS.
* AWS Systems Manager Automation.
* Other supported EventBridge targets.

Example use case:

When an EC2 instance is terminated, an EventBridge rule can invoke a Lambda function to record additional information or trigger an operational workflow.

```mermaid
flowchart TD
    A["EC2 Termination API Call"] --> B["CloudTrail Event"]
    B --> C["Amazon EventBridge"]
    C --> D["Event Rule"]
    D --> E["Lambda Function"]
    D --> F["SNS Notification"]
    E --> G["Automated Response"]
```

Example EventBridge event pattern:

```json
{
  "source": [
    "aws.ec2"
  ],
  "detail-type": [
    "AWS API Call via CloudTrail"
  ],
  "detail": {
    "eventSource": [
      "ec2.amazonaws.com"
    ],
    "eventName": [
      "TerminateInstances"
    ]
  }
}
```

This pattern matches EC2 termination API events delivered through CloudTrail.

An EventBridge rule can be created with:

```bash
aws events put-rule \
  --name EC2TerminationMonitoring \
  --event-pattern file://event-pattern.json \
  --state ENABLED
```

EventBridge can provide near-real-time event-driven automation without requiring continuous log-file polling.

# 🗁 CloudTrail Insights

CloudTrail Insights identifies unusual activity patterns associated with supported management API activity.

It uses machine learning to establish a baseline and detect unusual changes in API call rates or error rates.

Examples:

* Unexpected increases in EC2 management API calls.
* Unusual changes in IAM API activity.
* Sudden increases in failed API requests.
* Unexpected changes in resource-management behavior.

CloudTrail Insights generates Insights events that can be investigated through supported CloudTrail interfaces and integrations.

Insights is useful for identifying unusual account activity that might not be obvious from individual events.

It is not a replacement for a complete security monitoring system.

# 🗁 CloudTrail Lake

CloudTrail Lake is a managed data lake capability for collecting, storing, and querying CloudTrail events.

It provides SQL-based analysis through event data stores.

Unlike basic Event History, CloudTrail Lake supports longer-term analysis based on the configured event data store and retention settings.

Important concepts:

**Event data store**

A logical repository that collects and retains selected event data.

**Event selectors**

Define which events are included in the event data store.

**SQL queries**

Allow investigators to analyze collected event data.

**Retention period**

Controls how long event data is retained.

Typical architecture:

```mermaid
flowchart TD
    A["AWS Accounts"] --> B["CloudTrail Events"]
    B --> C["CloudTrail Lake"]
    C --> D["Event Data Store"]
    D --> E["SQL Queries"]
    E --> F["Security Investigation"]
    E --> G["Compliance Reporting"]
    E --> H["Operational Analysis"]
```

CloudTrail Lake is useful when teams need centralized event analysis without building and maintaining a separate query infrastructure.

# 🗁 Querying CloudTrail Lake

CloudTrail Lake supports SQL queries against event data stores.

Example: Find events associated with IAM user creation.

```sql
SELECT
    eventTime,
    eventName,
    userIdentity,
    sourceIPAddress
FROM
    <event_data_store_id>
WHERE
    eventSource = 'iam.amazonaws.com'
    AND eventName = 'CreateUser'
ORDER BY
    eventTime DESC
```

Example: Investigate S3 bucket deletion events.

```sql
SELECT
    eventTime,
    eventName,
    userIdentity,
    awsRegion,
    sourceIPAddress
FROM
    <event_data_store_id>
WHERE
    eventSource = 's3.amazonaws.com'
    AND eventName = 'DeleteBucket'
ORDER BY
    eventTime DESC
```

Example: Find failed API operations.

```sql
SELECT
    eventTime,
    eventSource,
    eventName,
    errorCode,
    errorMessage,
    userIdentity
FROM
    <event_data_store_id>
WHERE
    errorCode IS NOT NULL
ORDER BY
    eventTime DESC
```

The event data store identifier is used as the query source in CloudTrail Lake query workflows. Actual query syntax and available fields should be checked against the event data store schema.

# 🗁 Starting a CloudTrail Lake Query

A query can be started through the AWS CLI.

Example:

```bash
aws cloudtrail start-query \
  --query-statement "SELECT eventTime, eventName FROM <event_data_store_id> LIMIT 10"
```

Retrieve query status and results using the returned query ID:

```bash
aws cloudtrail describe-query \
  --event-data-store <event-data-store-id> \
  --query-id <query-id>
```

```bash
aws cloudtrail get-query-results \
  --event-data-store <event-data-store-id> \
  --query-id <query-id>
```

Query execution and result retrieval depend on the event data store, query permissions, and service configuration.

# 🗁 CloudTrail Security and IAM Permissions

CloudTrail is a security-sensitive service because it contains detailed information about account activity.

Important permissions include:

| Permission | Purpose |
|---|---|
| `cloudtrail:LookupEvents` | Search Event History |
| `cloudtrail:DescribeTrails` | View trail configuration |
| `cloudtrail:CreateTrail` | Create trails |
| `cloudtrail:StartLogging` | Start trail logging |
| `cloudtrail:StopLogging` | Stop trail logging |
| `cloudtrail:PutEventSelectors` | Configure event selectors |
| `cloudtrail:StartQuery` | Start CloudTrail Lake queries |
| `cloudtrail:GetQueryResults` | Retrieve query results |

Production access should be separated by responsibility.

For example:

* Security analysts may need read-only event access.
* Cloud administrators may manage trail configurations.
* Audit teams may need access to archived logs.
* Only designated administrators should be able to disable or modify critical audit controls.

Use IAM policies and organizational controls to protect the audit infrastructure.

# 🗁 Protecting CloudTrail Logs

CloudTrail logs should be protected against unauthorized access, modification, and deletion.

Recommended controls:

* Use a dedicated audit account where appropriate.
* Store logs in a centralized S3 bucket.
* Enable S3 versioning.
* Enable server-side encryption.
* Restrict bucket access using IAM and bucket policies.
* Enable CloudTrail log file integrity validation.
* Consider S3 Object Lock for immutable retention requirements.
* Use multi-Region trails for broader account coverage.
* Monitor changes to trails and event selectors.
* Alert on attempts to disable or modify logging.
* Limit access to CloudTrail Lake event data stores.
* Regularly test audit log retrieval and integrity validation.

An effective audit architecture should protect both the recorded events and the mechanisms responsible for collecting them.

# 🗁 Detecting Suspicious Activity

CloudTrail can help identify suspicious account activity.

Examples include:

**Unexpected IAM changes**

```text
CreateAccessKey
CreateLoginProfile
AttachUserPolicy
PutUserPolicy
CreatePolicyVersion
```

**Security group changes**

```text
AuthorizeSecurityGroupIngress
RevokeSecurityGroupIngress
ModifySecurityGroupRules
```

**S3 security changes**

```text
PutBucketPolicy
PutBucketAcl
PutPublicAccessBlock
DeleteBucketPolicy
```

**Audit configuration changes**

```text
StopLogging
DeleteTrail
UpdateTrail
PutEventSelectors
```

These events can be monitored through EventBridge rules, CloudWatch Logs, CloudTrail Lake queries, and supported security services.

Not every occurrence of these operations is malicious. Investigations should consider the identity, source, timing, resource, and surrounding activity.

# 🗁 CloudTrail vs CloudWatch

CloudTrail and CloudWatch are complementary services, but they solve different problems.

| Feature | CloudTrail | CloudWatch |
|---|---|---|
| Primary purpose | API activity auditing | Monitoring and observability |
| Main data | Account activity events | Metrics, logs, and telemetry |
| Main question | Who performed an action? | How is the system performing? |
| Security auditing | Core capability | Supports monitoring and alerting |
| Performance monitoring | Not its primary purpose | Core capability |
| API history | Yes | Not its primary purpose |
| Metric alarms | Not its primary purpose | Yes |
| Dashboards | Event analysis through supported integrations | Yes |
| Log analysis | Event history and CloudTrail Lake | Logs Insights |

Example:

If an EC2 instance experiences high CPU utilization, CloudWatch helps identify the performance problem.

If an administrator changes the instance configuration, CloudTrail helps identify who performed the API operation.

Using both services provides a more complete operational and security picture.

# 🗁 CloudTrail vs AWS Config

AWS Config and CloudTrail also serve different purposes.

| Feature | CloudTrail | AWS Config |
|---|---|---|
| Main focus | Activity history | Resource configuration history |
| Records | API and account events | Resource configuration changes and evaluations |
| Main question | Who changed something? | What configuration changed? |
| Audit use | Identity and activity investigation | Configuration compliance |
| Rules | Event selectors and event data stores | Config rules and conformance packs |
| Timeline | API activity timeline | Resource configuration timeline |

Example:

CloudTrail can show that a user modified an EC2 security group.

AWS Config can help show how the security group's configuration changed and whether it complies with defined rules.

Together, they provide stronger infrastructure governance.

# 🗁 CloudTrail Troubleshooting

### 🖆 No Events Appearing in Event History

Possible causes:

* The wrong AWS Region is selected.
* The selected time range is incorrect.
* The expected activity is not recorded as a supported management event.
* The event has not yet become available.
* Search filters are too restrictive.

Solution:

* Check the correct Region.
* Expand the time range.
* Remove restrictive filters.
* Verify the event category.
* Confirm the API operation was performed.

### 🖆 CloudTrail Trail Is Not Delivering Logs

Possible causes:

* Trail logging is stopped.
* The S3 bucket policy is incorrect.
* The CloudTrail service lacks permission to deliver objects.
* The destination bucket is unavailable.
* Encryption configuration prevents delivery.
* The trail is configured for different Regions or event selectors.

Check trail status:

```bash
aws cloudtrail get-trail-status \
  --name OrganizationAuditTrail
```

Inspect the trail:

```bash
aws cloudtrail describe-trails \
  --trail-name-list OrganizationAuditTrail
```

Check the S3 bucket:

```bash
aws s3 ls \
  s3://company-cloudtrail-audit-logs/
```

### 🖆 S3 Data Events Are Missing

Possible causes:

* Data event selectors are not configured.
* The wrong resource ARN is selected.
* The event is outside the selected resource scope.
* The relevant operation is not covered by the configured selector.

Solution:

* Review the trail's advanced event selectors.
* Verify the resource ARN and prefix.
* Confirm the event category is Data.
* Test with a supported S3 object operation.

### 🖆 CloudTrail Lake Query Returns No Results

Possible causes:

* The event data store does not collect the required event category.
* The selected time range excludes the event.
* The query filters are too restrictive.
* Data has not yet been ingested.
* The query references incorrect field names.

Solution:

* Inspect the event data store configuration.
* Check event selectors.
* Widen the time range.
* Simplify the SQL query.
* Verify the event schema.

### 🖆 CloudTrail Logging Was Disabled

Possible causes:

* An administrator intentionally stopped logging.
* A compromised identity modified the trail.
* An automation workflow changed the configuration.
* Permissions were granted too broadly.

Investigation steps:

1. Search Event History for `StopLogging`.
2. Identify the associated identity.
3. Review the source IP address and user agent.
4. Check related IAM changes.
5. Review the trail configuration.
6. Restore logging after validating the intended configuration.
7. Investigate whether additional audit controls were modified.

# 🗁 Production Audit Architecture

A production AWS environment should maintain centralized and protected audit records.

Example architecture:

```mermaid
flowchart TD
    A["Production AWS Account"] --> D["Organization Trail"]
    B["Development AWS Account"] --> D
    C["Shared Services Account"] --> D
    D --> E["Central Security Account"]
    E --> F["S3 Audit Bucket"]
    E --> G["CloudWatch Logs"]
    E --> H["CloudTrail Lake"]
    F --> I["Long-Term Audit Retention"]
    G --> J["Monitoring and Alerts"]
    H --> K["Security Investigations"]
    J --> L["Incident Response"]
    K --> L
```

A mature implementation should include:

* Centralized multi-account event collection.
* Multi-Region trail coverage.
* Management event recording.
* Carefully selected data events.
* Protected S3 audit storage.
* Log integrity validation.
* CloudWatch monitoring for critical audit events.
* EventBridge rules for suspicious activity.
* CloudTrail Lake for advanced investigation.
* Documented retention and access policies.

# 🗁 Practical Exercise

Build a basic AWS auditing environment using CloudTrail.

Requirements:

* Create an S3 bucket for audit logs.
* Create a multi-Region CloudTrail trail.
* Enable management event recording.
* Enable S3 data event recording for a test bucket.
* Enable log file integrity validation.
* Perform test API operations.
* Inspect events through Event History.
* Verify delivered files in S3.
* Create an EventBridge rule for a selected API event.

Tasks:

1. Create a dedicated S3 bucket for CloudTrail logs.
2. Enable bucket versioning and encryption.
3. Configure the required CloudTrail bucket policy.
4. Create a multi-Region trail.
5. Enable management read and write events.
6. Configure S3 object-level data events for a test bucket.
7. Enable log file integrity validation.
8. Start trail logging.
9. Create an IAM user or role in a test environment.
10. Perform an IAM API operation.
11. Upload and delete a test S3 object.
12. Search for the corresponding events in Event History.
13. Inspect the delivered JSON files in S3.
14. Create an EventBridge rule for an IAM or EC2 event.
15. Document the audit architecture and findings.

# 🗁 Knowledge Check

1. What is AWS CloudTrail?
2. What information does a CloudTrail event contain?
3. What is the difference between management and data events?
4. Why are S3 object-level data events useful?
5. What is CloudTrail Event History?
6. How long does standard Event History retain management events?
7. What is a CloudTrail trail?
8. What is the difference between single-Region and multi-Region trails?
9. What is an organization trail?
10. Why should CloudTrail logs be stored in a protected S3 bucket?
11. What is CloudTrail log file integrity validation?
12. How does CloudTrail integrate with CloudWatch Logs?
13. How can EventBridge respond to CloudTrail events?
14. What is CloudTrail Lake?
15. How does CloudTrail differ from CloudWatch?
16. How does CloudTrail differ from AWS Config?
17. Why should audit logs be protected against deletion and modification?
18. Which CloudTrail events could indicate unauthorized IAM changes?

# 🗁 Summary

AWS CloudTrail provides visibility into activities performed within AWS accounts by recording supported API and account events.

Management events track control-plane operations, data events track supported resource-level activity, and network activity events provide visibility into supported network-related API activity.

Event History provides a recent management event view, while trails support event delivery and long-term auditing. CloudTrail Lake provides SQL-based analysis of collected events.

CloudTrail integrates with Amazon S3, CloudWatch Logs, and EventBridge to support centralized auditing, monitoring, and automated responses.

For production environments, use multi-Region coverage, centralized log storage, carefully configured event selectors, integrity validation, and restrictive access controls to build a reliable AWS audit architecture.
