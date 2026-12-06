# AWS IAM Policies

AWS Identity and Access Management (IAM) policies are JSON documents that define permissions in AWS. They determine which actions an identity can perform, which resources those actions can affect, and under what conditions access is allowed.

Policies are central to AWS authorization. IAM users, groups, and roles receive permissions through policies, while resource-based policies can grant access directly to AWS resources.

For example, an application running on an EC2 instance might need permission to read objects from a specific S3 bucket. An IAM policy can grant `s3:GetObject` access to that bucket without allowing the application to access other buckets.

# 🗁 Learning Objectives

By the end of this document, you should understand:

* What IAM policies are and how AWS evaluates them.
* The different types of IAM policies.
* The structure and elements of a policy document.
* How to define actions, resources, and conditions.
* How to create and manage customer-managed policies.
* How to use policy variables and condition operators.
* How to validate and test IAM policies.
* How to apply policy design best practices.

# 🗁 What Is an IAM Policy?

An IAM policy is a JSON document containing permission statements.

A policy statement describes:

* **Effect:** Whether access is allowed or denied.
* **Action:** Which AWS API operations are permitted or denied.
* **Resource:** Which AWS resources the statement applies to.
* **Condition:** Optional requirements that must be satisfied for the statement to apply.
* **Principal:** The identity receiving access, primarily used in resource-based policies.

A simple policy might allow an IAM identity to list and read objects from one S3 bucket.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadApplicationFiles",
      "Effect": "Allow",
      "Action": [
        "s3:ListBucket",
        "s3:GetObject"
      ],
      "Resource": [
        "arn:aws:s3:::application-files",
        "arn:aws:s3:::application-files/*"
      ]
    }
  ]
}
```

This policy allows listing the bucket and retrieving its objects. It does not grant permission to upload, modify, or delete objects.

# 🗁 How IAM Policies Work

Policies participate in AWS authorization whenever a principal attempts to perform an action.

A simplified authorization flow:

```mermaid
flowchart TD
    A["Principal requests an AWS action"] --> B["AWS identifies applicable policies"]
    B --> C["Evaluate explicit Deny"]
    C --> D{"Explicit Deny found?"}
    D -->|Yes| E["Request denied"]
    D -->|No| F["Evaluate applicable Allow statements"]
    F --> G{"Request explicitly allowed?"}
    G -->|No| H["Implicit Deny"]
    G -->|Yes| I["Evaluate other authorization controls"]
    I --> J{"All required checks pass?"}
    J -->|Yes| K["Access granted"]
    J -->|No| E
```

The central rule is:

* An explicit `Deny` overrides an `Allow`.
* An explicit `Allow` is required for access.
* If no applicable `Allow` exists, access is implicitly denied.
* Other applicable controls, such as permissions boundaries, service control policies, session policies, and resource policies, can further restrict or influence authorization.

The exact evaluation process depends on the principal type, resource, and AWS service involved.

# 🗁 Types of IAM Policies

AWS supports several policy categories.

### 🖆 Identity-Based Policies

Identity-based policies attach to IAM users, groups, or roles.

They define what actions an identity can perform.

Example:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowEC2ReadOperations",
      "Effect": "Allow",
      "Action": [
        "ec2:DescribeInstances",
        "ec2:DescribeVolumes"
      ],
      "Resource": "*"
    }
  ]
}
```

Common use cases:

* Granting developers access to AWS services.
* Giving EC2 roles access to S3.
* Allowing administrators to manage selected resources.
* Defining application execution permissions.

### 🖆 Resource-Based Policies

Resource-based policies attach directly to supported AWS resources.

They specify which principals can access the resource and what actions they can perform.

For example, an S3 bucket policy can grant access to a role from another AWS account.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowExternalRoleReadAccess",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::222233334444:role/ExternalApplicationRole"
      },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::shared-data/*"
    }
  ]
}
```

Common examples include:

* S3 bucket policies.
* SQS queue policies.
* SNS topic policies.
* AWS KMS key policies.
* Lambda function resource policies.

Unlike identity-based policies, resource-based policies normally include a `Principal` element.

### 🖆 AWS Managed Policies

AWS managed policies are created and maintained by AWS.

They provide predefined permissions for common use cases.

Examples include:

* `ReadOnlyAccess`
* `AdministratorAccess`
* `AmazonS3ReadOnlyAccess`
* `AmazonEC2ReadOnlyAccess`

AWS can update these policies as services and recommended permissions evolve.

Before attaching one, review its permissions to understand the access it grants.

### 🖆 Customer Managed Policies

Customer managed policies are policies created and maintained within your AWS account.

They can be attached to multiple users, groups, and roles.

Advantages:

* Reusable permission definitions.
* Centralized policy management.
* Version management.
* Better consistency across identities.
* Easier permission auditing.

Example naming convention:

```text
ApplicationS3ReadOnly
DeveloperEC2ReadOnly
ProductionDeploymentPolicy
DatabaseMonitoringPolicy
```

Customer managed policies are generally preferable to duplicating the same inline policy across multiple identities.

### 🖆 Inline Policies

Inline policies are embedded directly into one IAM user, group, or role.

They have a one-to-one relationship with the identity.

Use them when permissions are tightly coupled to a single identity and should not be reused independently.

For most reusable permission sets, customer managed policies are easier to maintain.

# 🗁 Managed Policies vs Inline Policies

| Feature | Managed policy | Inline policy |
|---|---|---|
| Reusable | Yes | No |
| Independent resource | Yes | No |
| Attached to multiple identities | Yes | No |
| Centralized updates | Yes | No |
| Version management | Yes, customer managed policies | No |
| Typical use | Shared permissions | Identity-specific permissions |

AWS managed policies and customer managed policies are both managed policies, but their ownership and update responsibilities differ.

# 🗁 IAM Policy Document Structure

A policy document uses JSON.

The following example demonstrates its major elements:

```json
{
  "Version": "2012-10-17",
  "Id": "ApplicationStoragePolicy",
  "Statement": [
    {
      "Sid": "AllowObjectRead",
      "Effect": "Allow",
      "Principal": "*",
      "Action": [
        "s3:GetObject"
      ],
      "NotAction": [],
      "Resource": [
        "arn:aws:s3:::application-files/*"
      ],
      "NotResource": [],
      "Condition": {
        "StringEquals": {
          "aws:RequestedRegion": "ap-southeast-1"
        }
      }
    }
  ]
}
```

Not every element is valid or necessary in every policy type. For example, `Principal` is used in resource-based policies and trust policies, not ordinary identity-based permission statements.

### 🖆 Version

The `Version` element identifies the policy language version.

The standard value for current IAM policies is:

```json
"Version": "2012-10-17"
```

This is the policy language version, not the date when the policy was created.

### 🖆 Id

The optional `Id` element identifies the policy document.

```json
"Id": "ApplicationStoragePolicy"
```

It is useful for organizing and identifying policies but is not required.

### 🖆 Statement

The `Statement` element contains one or more permission statements.

```json
"Statement": [
  {
    "Effect": "Allow",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::application-files/*"
  }
]
```

Each statement represents a permission rule.

### 🖆 Sid

`Sid` means statement identifier.

It is an optional identifier used to distinguish statements.

```json
"Sid": "AllowApplicationObjectRead"
```

Use descriptive values to make policies easier to understand and maintain.

### 🖆 Effect

The `Effect` element defines the authorization result of a matching statement.

Supported values:

```json
"Effect": "Allow"
```

```json
"Effect": "Deny"
```

An explicit deny takes precedence over an applicable allow.

### 🖆 Principal

The `Principal` element identifies who is allowed or denied access.

It is primarily used in resource-based policies and IAM role trust policies.

Example:

```json
"Principal": {
  "AWS": "arn:aws:iam::111122223333:root"
}
```

The account principal represents the AWS account as a whole for cross-account authorization. It does not automatically grant every identity in that account access; the account must also authorize the relevant identity.

### 🖆 Action

The `Action` element specifies AWS API operations.

Example:

```json
"Action": [
  "s3:GetObject",
  "s3:PutObject",
  "s3:ListBucket"
]
```

Actions generally follow this format:

```text
service-prefix:ActionName
```

Examples:

```text
s3:GetObject
s3:PutObject
ec2:DescribeInstances
lambda:InvokeFunction
dynamodb:GetItem
```

Action names are case-sensitive.

### 🖆 NotAction

`NotAction` identifies actions excluded from a statement's action matching.

Example:

```json
{
  "Effect": "Allow",
  "NotAction": "iam:*",
  "Resource": "*"
}
```

This is not equivalent to explicitly listing every permitted action. Its meaning depends on the applicable resources and service authorization model.

Use `NotAction` carefully because it can grant broader permissions than intended as AWS adds new actions.

### 🖆 Resource

The `Resource` element specifies the AWS resources to which the statement applies.

Example:

```json
"Resource": "arn:aws:s3:::application-files/*"
```

A resource ARN generally follows this structure:

```text
arn:partition:service:region:account-id:resource
```

Example:

```text
arn:aws:ec2:ap-southeast-1:111122223333:instance/i-0123456789abcdef0
```

Not every service uses every ARN field. Some actions do not support resource-level permissions and therefore require:

```json
"Resource": "*"
```

Always check the service authorization reference to determine which resource types and actions support resource-level permissions.

### 🖆 NotResource

`NotResource` identifies resources excluded from a statement.

Example:

```json
{
  "Effect": "Deny",
  "Action": "s3:DeleteObject",
  "NotResource": "arn:aws:s3:::protected-data/*"
}
```

This denies deletion for resources other than those matching the specified ARN.

Use it carefully because its scope can be broader than expected.

### 🖆 Condition

The `Condition` element adds requirements that must be satisfied for a statement to apply.

Example:

```json
{
  "Effect": "Allow",
  "Action": "s3:GetObject",
  "Resource": "arn:aws:s3:::application-files/*",
  "Condition": {
    "IpAddress": {
      "aws:SourceIp": "203.0.113.10/32"
    }
  }
}
```

This allows object retrieval only when the request matches the specified source IP condition, assuming the required request context is available.

# 🗁 AWS Actions and Resources

IAM policies use service-specific action names and resource ARNs.

### 🖆 Service Prefixes

Examples:

| AWS service | Prefix | Example action |
|---|---|---|
| Amazon S3 | `s3` | `s3:GetObject` |
| Amazon EC2 | `ec2` | `ec2:DescribeInstances` |
| AWS Lambda | `lambda` | `lambda:InvokeFunction` |
| Amazon RDS | `rds` | `rds:DescribeDBInstances` |
| Amazon DynamoDB | `dynamodb` | `dynamodb:GetItem` |
| AWS IAM | `iam` | `iam:CreateRole` |
| Amazon SQS | `sqs` | `sqs:SendMessage` |

### 🖆 Wildcard Actions

IAM supports wildcard matching in action names.

Allow all S3 actions:

```json
{
  "Effect": "Allow",
  "Action": "s3:*",
  "Resource": "*"
}
```

Allow read-oriented S3 actions matching a naming pattern:

```json
{
  "Effect": "Allow",
  "Action": [
    "s3:Get*",
    "s3:List*"
  ],
  "Resource": "*"
}
```

Wildcards can simplify policies, but broad patterns can unintentionally include sensitive operations.

### 🖆 Resource ARNs

S3 bucket ARN:

```text
arn:aws:s3:::application-files
```

S3 object ARN:

```text
arn:aws:s3:::application-files/*
```

EC2 instance ARN:

```text
arn:aws:ec2:ap-southeast-1:111122223333:instance/i-0123456789abcdef0
```

Lambda function ARN:

```text
arn:aws:lambda:ap-southeast-1:111122223333:function:application-handler
```

DynamoDB table ARN:

```text
arn:aws:dynamodb:ap-southeast-1:111122223333:table/application-data
```

The bucket and its objects are different resource types. A policy that needs to list a bucket and read its objects usually requires both the bucket ARN and object ARN.

# 🗁 IAM Condition Operators

Condition operators define how AWS compares request context values with policy values.

### 🖆 String Operators

Common operators:

```text
StringEquals
StringNotEquals
StringLike
StringNotLike
```

Example:

```json
{
  "Condition": {
    "StringEquals": {
      "aws:RequestedRegion": "ap-southeast-1"
    }
  }
}
```

### 🖆 Numeric Operators

Common operators:

```text
NumericEquals
NumericNotEquals
NumericLessThan
NumericLessThanEquals
NumericGreaterThan
NumericGreaterThanEquals
```

Example:

```json
{
  "Condition": {
    "NumericLessThanEquals": {
      "s3:max-keys": "100"
    }
  }
}
```

Use condition keys supported by the relevant service and request context.

### 🖆 Date Operators

Common operators:

```text
DateEquals
DateNotEquals
DateLessThan
DateLessThanEquals
DateGreaterThan
DateGreaterThanEquals
```

Example:

```json
{
  "Condition": {
    "DateLessThan": {
      "aws:CurrentTime": "2027-01-01T00:00:00Z"
    }
  }
}
```

### 🖆 IP Address Operators

Common operators:

```text
IpAddress
NotIpAddress
```

Example:

```json
{
  "Condition": {
    "IpAddress": {
      "aws:SourceIp": [
        "203.0.113.0/24",
        "198.51.100.25/32"
      ]
    }
  }
}
```

### 🖆 Boolean Operators

Use `Bool` to compare Boolean context values.

Example:

```json
{
  "Condition": {
    "Bool": {
      "aws:SecureTransport": "true"
    }
  }
}
```

This condition can be used to require secure transport for supported requests.

### 🖆 Null Operator

The `Null` operator checks whether a condition key is absent from the request context.

Example:

```json
{
  "Condition": {
    "Null": {
      "aws:MultiFactorAuthPresent": "true"
    }
  }
}
```

This matches when the MFA context key is absent. It should not be treated as a general substitute for a positive MFA requirement.

### 🖆 ARN Operators

Common operators:

```text
ArnEquals
ArnLike
ArnNotEquals
ArnNotLike
```

Example:

```json
{
  "Condition": {
    "ArnLike": {
      "aws:PrincipalArn": "arn:aws:iam::111122223333:role/Development*"
    }
  }
}
```

# 🗁 Multiple Conditions

A policy can contain multiple condition operators and keys.

Example:

```json
{
  "Effect": "Allow",
  "Action": "s3:GetObject",
  "Resource": "arn:aws:s3:::application-files/*",
  "Condition": {
    "IpAddress": {
      "aws:SourceIp": "203.0.113.10/32"
    },
    "Bool": {
      "aws:SecureTransport": "true"
    }
  }
}
```

When multiple condition blocks are present, they must all evaluate to true for the statement to match.

Multiple values under a condition key are generally evaluated using the operator's set semantics. For example, positive operators commonly match if at least one supplied value matches. Negated operators and policy set qualifiers such as `ForAllValues` and `ForAnyValue` require particular care.

# 🗁 Policy Variables

IAM policy variables allow dynamic values to be inserted into policy elements.

A common variable is:

```text
${aws:username}
```

Example:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowUserOwnFolder",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject"
      ],
      "Resource": "arn:aws:s3:::user-storage/${aws:username}/*"
    }
  ]
}
```

This pattern can restrict users to their own folders when the principal context supplies the expected username value.

Other useful global context keys include:

```text
aws:PrincipalArn
aws:PrincipalAccount
aws:RequestedRegion
aws:SourceIp
aws:SecureTransport
aws:CurrentTime
```

Not all context keys are available in every request. Review AWS documentation for the specific key and service.

# 🗁 Example: S3 Read-Only Access

The following customer-managed policy allows listing one bucket and retrieving its objects.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ListApplicationBucket",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::application-files"
    },
    {
      "Sid": "ReadApplicationObjects",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::application-files/*"
    }
  ]
}
```

The two statements use different resource ARNs because listing a bucket and retrieving an object are separate permissions.

# 🗁 Example: EC2 Read-Only Access

This policy grants selected EC2 inspection permissions.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "InspectEC2Resources",
      "Effect": "Allow",
      "Action": [
        "ec2:DescribeInstances",
        "ec2:DescribeImages",
        "ec2:DescribeVolumes",
        "ec2:DescribeSnapshots",
        "ec2:DescribeSecurityGroups"
      ],
      "Resource": "*"
    }
  ]
}
```

Many EC2 `Describe` operations do not support resource-level permissions and require `"Resource": "*"`.

# 🗁 Example: Deny S3 Access Without TLS

This bucket policy denies object operations when the request does not use secure transport.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyInsecureTransport",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::application-files",
        "arn:aws:s3:::application-files/*"
      ],
      "Condition": {
        "Bool": {
          "aws:SecureTransport": "false"
        }
      }
    }
  ]
}
```

This is a resource-based policy. It is a useful defense-in-depth control for supported S3 requests.

# 🗁 Creating a Customer Managed Policy

You can create policies through the AWS Management Console or AWS CLI.

### 🖆 Create a Policy File

Create a file named `s3-read-only-policy.json`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ApplicationS3ReadOnly",
      "Effect": "Allow",
      "Action": [
        "s3:ListBucket",
        "s3:GetObject"
      ],
      "Resource": [
        "arn:aws:s3:::application-files",
        "arn:aws:s3:::application-files/*"
      ]
    }
  ]
}
```

### 🖆 Create the Policy

```bash
aws iam create-policy \
  --policy-name ApplicationS3ReadOnly \
  --policy-document file://s3-read-only-policy.json
```

The command returns the policy ARN and metadata.

### 🖆 Retrieve the Policy

```bash
aws iam get-policy \
  --policy-arn arn:aws:iam::111122223333:policy/ApplicationS3ReadOnly
```

Retrieve its default policy version:

```bash
aws iam get-policy-version \
  --policy-arn arn:aws:iam::111122223333:policy/ApplicationS3ReadOnly \
  --version-id v1
```

### 🖆 Attach the Policy to a Role

```bash
aws iam attach-role-policy \
  --role-name ApplicationRole \
  --policy-arn arn:aws:iam::111122223333:policy/ApplicationS3ReadOnly
```

### 🖆 Attach the Policy to a User

```bash
aws iam attach-user-policy \
  --user-name Developer \
  --policy-arn arn:aws:iam::111122223333:policy/ApplicationS3ReadOnly
```

### 🖆 Attach the Policy to a Group

```bash
aws iam attach-group-policy \
  --group-name Developers \
  --policy-arn arn:aws:iam::111122223333:policy/ApplicationS3ReadOnly
```

# 🗁 Updating a Customer Managed Policy

Customer managed policies support multiple versions.

When you update a policy, AWS creates a new version and can make it the default version.

Create a new version:

```bash
aws iam create-policy-version \
  --policy-arn arn:aws:iam::111122223333:policy/ApplicationS3ReadOnly \
  --policy-document file://updated-policy.json \
  --set-as-default
```

List policy versions:

```bash
aws iam list-policy-versions \
  --policy-arn arn:aws:iam::111122223333:policy/ApplicationS3ReadOnly
```

Set an earlier version as the default:

```bash
aws iam set-default-policy-version \
  --policy-arn arn:aws:iam::111122223333:policy/ApplicationS3ReadOnly \
  --version-id v1
```

Delete a non-default version:

```bash
aws iam delete-policy-version \
  --policy-arn arn:aws:iam::111122223333:policy/ApplicationS3ReadOnly \
  --version-id v2
```

A customer managed policy supports up to five versions. If all version slots are occupied, delete a non-default version before creating another one.

# 🗁 Detaching and Deleting Policies

Detach a policy from a role:

```bash
aws iam detach-role-policy \
  --role-name ApplicationRole \
  --policy-arn arn:aws:iam::111122223333:policy/ApplicationS3ReadOnly
```

Detach it from a user:

```bash
aws iam detach-user-policy \
  --user-name Developer \
  --policy-arn arn:aws:iam::111122223333:policy/ApplicationS3ReadOnly
```

Detach it from a group:

```bash
aws iam detach-group-policy \
  --group-name Developers \
  --policy-arn arn:aws:iam::111122223333:policy/ApplicationS3ReadOnly
```

Delete the customer managed policy:

```bash
aws iam delete-policy \
  --policy-arn arn:aws:iam::111122223333:policy/ApplicationS3ReadOnly
```

A policy must be detached from all identities and have its non-default versions removed before it can be deleted.

# 🗁 Policy Validation and Testing

Policy validation helps identify syntax problems, security concerns, and permission mismatches before deployment.

### 🖆 IAM Policy Validator

Use IAM Access Analyzer policy validation to identify policy errors and security findings.

Example CLI command:

```bash
aws accessanalyzer validate-policy \
  --policy-type IDENTITY_POLICY \
  --policy-document file://s3-read-only-policy.json
```

For a resource policy, specify an appropriate policy type and resource type where required.

Validation can identify:

* Invalid JSON policy syntax.
* Unsupported actions.
* Invalid policy elements.
* Overly broad permissions.
* Security-related policy findings.

### 🖆 IAM Policy Simulator

The IAM Policy Simulator helps test whether a principal can perform a particular action against a resource.

Example:

```bash
aws iam simulate-principal-policy \
  --policy-source-arn arn:aws:iam::111122223333:role/ApplicationRole \
  --action-names s3:GetObject \
  --resource-arns arn:aws:s3:::application-files/example.txt
```

The result includes an evaluation decision and details about the policies involved.

The simulator is useful, but it does not reproduce every authorization behavior in every AWS service. Verify important permissions through controlled integration tests as well.

# 🗁 Policy Management Architecture

A typical application permission design uses reusable managed policies attached to IAM roles.

```mermaid
flowchart TD
    A["Application Workload"] --> B["IAM Role"]
    B --> C["Customer Managed Policy"]
    B --> D["AWS Managed Policy"]
    C --> E["S3 Read Permissions"]
    D --> F["CloudWatch Permissions"]
    E --> G["Application S3 Bucket"]
    F --> H["CloudWatch Logs"]
```

The application assumes the role and receives temporary credentials. AWS evaluates the applicable policies when the application makes requests.

# 🗁 Common IAM Policy Mistakes

### 🖆 Using Resource Wildcards Unnecessarily

Problem:

```json
{
  "Effect": "Allow",
  "Action": "s3:*",
  "Resource": "*"
}
```

This grants broad S3 permissions.

Better:

```json
{
  "Effect": "Allow",
  "Action": [
    "s3:GetObject",
    "s3:ListBucket"
  ],
  "Resource": [
    "arn:aws:s3:::application-files",
    "arn:aws:s3:::application-files/*"
  ]
}
```

### 🖆 Using an Object ARN for Bucket-Level Actions

Problem:

```json
{
  "Effect": "Allow",
  "Action": "s3:ListBucket",
  "Resource": "arn:aws:s3:::application-files/*"
}
```

`ListBucket` applies to the bucket itself, not its objects.

Correct:

```json
{
  "Effect": "Allow",
  "Action": "s3:ListBucket",
  "Resource": "arn:aws:s3:::application-files"
}
```

### 🖆 Forgetting Explicit Deny

An explicit deny in another applicable policy can override an allow.

For example, a role may have an S3 read policy but still be denied by a bucket policy or an organizational control.

Always investigate the complete authorization context.

### 🖆 Assuming Every Action Supports Resource-Level Permissions

Some AWS actions require `"Resource": "*"`.

Do not invent resource ARNs for actions that do not support them. Consult the AWS service authorization reference.

### 🖆 Using Overly Broad NotAction Statements

`NotAction` can create unexpected permissions, especially when combined with broad resource patterns.

Prefer explicit action lists when the intended permissions are known.

### 🖆 Ignoring Condition-Key Availability

A condition may not work as expected if its context key is absent from the request.

Understand the behavior of missing keys, negated operators, and set operators before relying on them for security controls.

# 🗁 IAM Policy Best Practices

* Apply least-privilege permissions.
* Prefer customer managed policies for reusable permission sets.
* Use resource-level permissions whenever supported.
* Avoid unnecessary `"Action": "*"` and `"Resource": "*"` combinations.
* Use explicit denies for carefully defined security restrictions.
* Use conditions to restrict access by network, region, transport security, or other supported context.
* Separate policies by application responsibility and environment.
* Use descriptive policy names and statement identifiers.
* Review AWS managed policies before attaching them.
* Validate policies before deployment.
* Test permissions using the IAM Policy Simulator and controlled integration tests.
* Monitor policy changes and permission usage.
* Remove unused policies and unnecessary permissions.
* Store policy documents in version control and review changes through code review.
* Use infrastructure as code for repeatable IAM policy deployment.

# 🗁 Practical Exercise

Build a customer managed policy for an application that needs read-only access to a specific S3 bucket.

Requirements:

* Allow listing `application-files`.
* Allow reading objects inside that bucket.
* Do not allow object uploads.
* Do not allow object deletion.
* Do not grant access to other buckets.

Tasks:

1. Create `application-s3-read-only.json`.
2. Validate the policy with IAM Access Analyzer.
3. Create the customer managed policy.
4. Attach it to an application IAM role.
5. Simulate `s3:GetObject` access to an object in the bucket.
6. Simulate `s3:PutObject` access to the same object.
7. Confirm that reading is allowed and uploading is not allowed by this policy.
8. Review the policy and identify every permission it grants.

# 🗁 Knowledge Check

1. What is the primary purpose of an IAM policy?
2. What is the difference between identity-based and resource-based policies?
3. What is the difference between AWS managed and customer managed policies?
4. Why is `s3:ListBucket` associated with the bucket ARN rather than the object ARN?
5. What does an explicit `Deny` do when another policy allows the same action?
6. What is the purpose of the `Condition` element?
7. What does the `${aws:username}` policy variable represent?
8. How many versions can a customer managed policy have?
9. Which AWS tool can validate IAM policy documents?
10. Why should wildcard permissions be avoided when narrower permissions are possible?

# 🗁 Summary

AWS IAM policies define permissions through JSON documents. They specify the effect, actions, resources, and optional conditions that determine whether an AWS request is authorized.

The major policy categories include identity-based policies, resource-based policies, AWS managed policies, customer managed policies, and inline policies.

Understanding policy structure, action names, resource ARNs, condition operators, and policy evaluation is essential for building secure AWS environments.

Well-designed IAM policies make access control reusable, auditable, predictable, and aligned with the principle of least privilege.
