# AWS IAM Troubleshooting

AWS Identity and Access Management (IAM) troubleshooting is the process of identifying and resolving permission, authentication, authorization, role-assumption, and access-control problems in AWS environments.

IAM controls who can access AWS resources, which actions they can perform, and under what conditions those actions are permitted.

IAM troubleshooting requires understanding how AWS evaluates identity-based policies, resource-based policies, permissions boundaries, service control policies, session policies, and explicit deny statements.

# 🗁 IAM Authorization Fundamentals

### 🖆 Authentication vs Authorization

Authentication verifies the identity of a user, application, or service.

Authorization determines whether that authenticated identity is permitted to perform a particular action on a resource.

| Concept | Purpose | Example |
|---|---|---|
| Authentication | Verifies identity | Signing in with IAM credentials |
| Authorization | Determines permissions | Allowing `s3:GetObject` |
| Principal | Identity making a request | IAM user, role, or AWS service |
| Action | Operation being requested | `ec2:StartInstances` |
| Resource | AWS object being accessed | An EC2 instance or S3 bucket |
| Condition | Additional authorization requirement | Restricting access by IP address |
| Policy | Defines permissions | IAM JSON policy |

### 🖆 How AWS Evaluates Permissions

AWS evaluates applicable policies and authorization controls to determine whether a request is allowed.

Important principles:

* By default, requests are implicitly denied.
* An applicable explicit deny overrides an allow.
* An applicable allow is required.
* Permissions boundaries limit the maximum permissions available to an IAM user or role.
* Service control policies limit permissions available to principals in an AWS Organizations account.
* Session policies can further restrict temporary role sessions.
* Resource-based policies can grant permissions directly to principals, subject to the applicable service and principal type.

### 🖆 IAM Authorization Decision Flow

```mermaid
flowchart TD
    A["AWS API Request"]
    B["Authenticate Principal"]
    C["Identify Requested Action and Resource"]
    D["Evaluate Applicable Policies"]
    E{"Explicit Deny?"}
    F{"Required Allow Exists?"}
    G["Evaluate Permission Boundaries and Organization Controls"]
    H{"Request Within Permission Limits?"}
    I["Access Denied"]
    J["Access Allowed"]

    A --> B --> C --> D --> E
    E -->|Yes| I
    E -->|No| F
    F -->|No| I
    F -->|Yes| G
    G --> H
    H -->|No| I
    H -->|Yes| J
```

### 🖆 Common IAM Troubleshooting Categories

| Category | Typical Problem |
|---|---|
| Authentication | Invalid credentials |
| Authorization | AccessDenied error |
| IAM user | Missing permissions |
| IAM role | Cannot assume role |
| IAM policy | Incorrect action or resource |
| Trust policy | Principal is not trusted |
| Permissions boundary | Permission is restricted |
| SCP | Organization-level restriction |
| Resource policy | Resource denies access |
| Session policy | Temporary session is restricted |
| MFA | Required MFA condition is not satisfied |
| Access key | Inactive or invalid credentials |
| Service-linked role | Required service permissions are unavailable |

# 🗁 IAM Access Denied Problems

An `AccessDenied` error indicates that an AWS request was not authorized.

The request may be denied by an identity policy, resource policy, permissions boundary, service control policy, session policy, or another applicable authorization mechanism.

### 🖆 Common AccessDenied Errors

Examples include:

```text
An error occurred (AccessDenied) when calling the ListBuckets operation:
Access Denied
```

```text
User is not authorized to perform:
s3:GetObject on resource
```

```text
AccessDeniedException:
User is not authorized to perform this operation.
```

```text
User is not authorized to perform:
iam:PassRole
```

### 🖆 Identify the Current IAM Identity

Use:

```bash
aws sts get-caller-identity
```

Example response:

```json
{
  "UserId": "AIDAEXAMPLEUSER",
  "Account": "123456789012",
  "Arn": "arn:aws:iam::123456789012:user/developer"
}
```

This identifies the AWS principal associated with the current credentials.

For an assumed role, the ARN typically contains an assumed-role session identity.

### 🖆 Inspect the Current AWS CLI Configuration

```bash
aws configure list
```

Inspect available profiles:

```bash
aws configure list-profiles
```

Use a specific profile:

```bash
aws sts get-caller-identity \
  --profile development
```

### 🖆 Common Causes of AccessDenied

* The identity policy does not allow the requested action.
* The policy specifies the wrong resource ARN.
* A policy contains an explicit deny.
* The permissions boundary excludes the action.
* An SCP restricts the action.
* A resource-based policy denies access.
* A session policy restricts the role session.
* A required condition is not satisfied.
* The request uses an unexpected IAM identity.
* The principal lacks permission to pass an IAM role.

### 🖆 AccessDenied Troubleshooting Procedure

1. Identify the principal using `aws sts get-caller-identity`.
2. Identify the exact AWS API action.
3. Identify the resource ARN.
4. Inspect identity-based policies.
5. Inspect resource-based policies.
6. Check permissions boundaries.
7. Check applicable SCPs.
8. Inspect session policies.
9. Check policy conditions.
10. Verify the result with a controlled test.

### 🖆 Example: Missing S3 Permission

Suppose an application receives:

```text
AccessDenied: s3:GetObject
```

A policy allowing object retrieval might look like:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::application-data/*"
    }
  ]
}
```

This policy permits object retrieval from the specified bucket's objects.

It does not automatically grant permission to list the bucket. That requires the appropriate `s3:ListBucket` permission on the bucket ARN.

# 🗁 IAM User Troubleshooting

IAM users represent identities within an AWS account.

A user may experience access problems because of incorrect credentials, missing policies, disabled access keys, MFA requirements, or account configuration.

### 🖆 Inspect IAM Users

List users:

```bash
aws iam list-users
```

Inspect a specific user:

```bash
aws iam get-user \
  --user-name developer
```

### 🖆 Inspect Attached User Policies

List managed policies attached to a user:

```bash
aws iam list-attached-user-policies \
  --user-name developer
```

List inline policies:

```bash
aws iam list-user-policies \
  --user-name developer
```

Inspect an inline policy:

```bash
aws iam get-user-policy \
  --user-name developer \
  --policy-name DeveloperInlinePolicy
```

### 🖆 Inspect Group Membership

List groups associated with a user:

```bash
aws iam list-groups-for-user \
  --user-name developer
```

Inspect group policies:

```bash
aws iam list-attached-group-policies \
  --group-name Developers
```

A user's effective permissions can come from policies attached directly to the user and policies inherited through groups.

### 🖆 Common IAM User Problems

| Problem | Possible Cause |
|---|---|
| Console sign-in fails | Incorrect password or sign-in configuration |
| API calls fail | Missing access key or incorrect credentials |
| AWS service access denied | Missing permissions |
| MFA verification fails | Incorrect or unavailable MFA device |
| Access key does not work | Inactive, deleted, or incorrect key |
| User cannot assume role | Missing `sts:AssumeRole` permission or trust |

### 🖆 Inspect Access Keys

List access keys:

```bash
aws iam list-access-keys \
  --user-name developer
```

Inspect access key status:

```bash
aws iam list-access-keys \
  --user-name developer \
  --query "AccessKeyMetadata[].{ID:AccessKeyId,Status:Status,Created:CreateDate}"
```

Access keys should be rotated according to organizational security requirements.

Never include secret access keys in logs, source code repositories, or troubleshooting reports.

# 🗁 IAM Role Troubleshooting

IAM roles provide temporary credentials to trusted principals.

They are commonly used by EC2 instances, Lambda functions, ECS tasks, applications, and users accessing another AWS account.

### 🖆 Common IAM Role Problems

* Role assumption fails.
* Trust policy does not allow the principal.
* Principal lacks `sts:AssumeRole`.
* Role permissions are insufficient.
* Instance profile is missing.
* Lambda execution role is incorrect.
* Role session duration is exceeded.
* External ID condition is not satisfied.
* MFA condition is not satisfied.

### 🖆 Inspect IAM Roles

List roles:

```bash
aws iam list-roles
```

Inspect a role:

```bash
aws iam get-role \
  --role-name ApplicationRole
```

### 🖆 Inspect Role Policies

List attached managed policies:

```bash
aws iam list-attached-role-policies \
  --role-name ApplicationRole
```

List inline policies:

```bash
aws iam list-role-policies \
  --role-name ApplicationRole
```

Inspect an inline policy:

```bash
aws iam get-role-policy \
  --role-name ApplicationRole \
  --policy-name ApplicationInlinePolicy
```

### 🖆 Understand Role Trust Policies

A trust policy specifies which principals may assume a role.

Example trust policy for an EC2 service role:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "ec2.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

The trust policy allows the EC2 service to assume the role.

It does not define what the role can do after assumption. Those permissions are defined by the role's permission policies.

### 🖆 Test Role Assumption

```bash
aws sts assume-role \
  --role-arn arn:aws:iam::123456789012:role/ApplicationRole \
  --role-session-name troubleshooting-session
```

Common errors include:

* `AccessDenied`: The caller or trust configuration does not authorize the request.
* `NoSuchEntity`: The specified role does not exist or the ARN is incorrect.
* `ExpiredToken`: The caller's temporary credentials have expired.
* `ValidationError`: One or more request parameters are invalid.

### 🖆 Role Assumption Troubleshooting Flow

```mermaid
flowchart TD
    A["AssumeRole Request"]
    B["Identify Caller"]
    C["Check Caller Identity Policy"]
    D["Inspect Target Role Trust Policy"]
    E["Check Conditions and External ID"]
    F["Check MFA Requirements"]
    G["Validate Role ARN and Account"]
    H["Assume Role"]
    I["Access Denied"]

    A --> B --> C --> D --> E --> F --> G --> H
    C -->|Denied| I
    D -->|Not Trusted| I
    E -->|Condition Failed| I
    F -->|MFA Required| I
    G -->|Invalid Configuration| I
```

# 🗁 IAM Policy Troubleshooting

IAM policies define permissions using JSON documents.

A policy statement specifies the effect, actions, resources, and optional conditions.

### 🖆 IAM Policy Structure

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

Important policy elements:

| Element | Purpose |
|---|---|
| Version | Policy language version |
| Statement | Contains permission statements |
| Sid | Optional statement identifier |
| Effect | Allow or Deny |
| Principal | Identifies the principal in policies that support it |
| Action | AWS API operations |
| NotAction | Actions excluded from the statement |
| Resource | Resources affected by the statement |
| NotResource | Resources excluded from the statement |
| Condition | Additional authorization requirements |

### 🖆 Common Policy Mistakes

* Incorrect action name.
* Incorrect resource ARN.
* Missing required action.
* Incorrect wildcard usage.
* Explicit deny statement.
* Invalid condition operator.
* Incorrect condition key.
* Incorrect account ID or Region in an ARN.
* Using a resource-level ARN where the action requires `"*"`.

### 🖆 Inspect Managed Policies

List policies:

```bash
aws iam list-policies \
  --scope Local
```

Inspect a policy:

```bash
aws iam get-policy \
  --policy-arn arn:aws:iam::123456789012:policy/ApplicationPolicy
```

Retrieve its default policy version:

```bash
aws iam get-policy-version \
  --policy-arn arn:aws:iam::123456789012:policy/ApplicationPolicy \
  --version-id v1
```

### 🖆 Validate Policy Syntax

Use IAM Access Analyzer policy validation:

```bash
aws accessanalyzer validate-policy \
  --policy-document file://policy.json \
  --policy-type IDENTITY_POLICY
```

For resource-based policies, use the applicable resource policy type supported by the validation API.

Policy validation can identify syntax errors, security warnings, and policy-quality findings. It does not guarantee that a request will be authorized at runtime.

### 🖆 Understand Resource ARN Problems

Consider an S3 bucket:

```text
arn:aws:s3:::application-data
```

And its objects:

```text
arn:aws:s3:::application-data/*
```

These are different resources.

For example:

* `s3:ListBucket` applies to the bucket ARN.
* `s3:GetObject` applies to object ARNs.

Using the wrong ARN is a common cause of S3 authorization failures.

### 🖆 Policy Evaluation Troubleshooting

```mermaid
flowchart TD
    A["Request Denied"]
    B["Inspect Policy JSON"]
    C["Verify Action"]
    D["Verify Resource ARN"]
    E["Check Explicit Deny"]
    F["Inspect Conditions"]
    G["Check Other Policy Layers"]
    H["Validate Policy"]
    I["Retest Request"]

    A --> B --> C --> D --> E --> F --> G --> H --> I
```

# 🗁 Permissions Boundary Troubleshooting

A permissions boundary defines the maximum permissions an IAM user or role can receive through identity-based policies.

A permissions boundary does not independently grant permissions.

### 🖆 Common Boundary Problems

* The requested action is outside the boundary.
* A new policy grants permissions that the boundary does not permit.
* The boundary is attached to the wrong principal.
* A boundary condition excludes the requested resource.
* An administrator changes the boundary without considering existing permissions.

### 🖆 Inspect a User Permissions Boundary

```bash
aws iam get-user \
  --user-name developer \
  --query "User.PermissionsBoundary"
```

### 🖆 Inspect a Role Permissions Boundary

```bash
aws iam get-role \
  --role-name ApplicationRole \
  --query "Role.PermissionsBoundary"
```

### 🖆 Understand Boundary Evaluation

Suppose an identity policy allows:

```json
{
  "Effect": "Allow",
  "Action": "s3:*",
  "Resource": "*"
}
```

But its permissions boundary allows only:

```json
{
  "Effect": "Allow",
  "Action": [
    "s3:GetObject",
    "s3:ListBucket"
  ],
  "Resource": "*"
}
```

The principal cannot perform `s3:PutObject` merely because its identity policy allows it.

The boundary limits the permissions that can be exercised.

### 🖆 Troubleshooting Procedure

1. Identify the IAM user or role.
2. Check whether a permissions boundary exists.
3. Retrieve the boundary policy.
4. Inspect its default policy version.
5. Compare the requested action with the allowed actions.
6. Check the resource and conditions.
7. Confirm that the identity policy also allows the operation.
8. Apply an approved policy correction.

# 🗁 Service Control Policy Troubleshooting

Service Control Policies (SCPs) are organization-level permission controls in AWS Organizations.

They define the maximum permissions available to principals in member accounts.

An SCP does not grant permissions. IAM policies and other applicable authorization mechanisms must still allow the requested operation.

### 🖆 Common SCP Problems

* An SCP explicitly denies the requested action.
* An SCP allows only selected AWS Regions.
* A new SCP restricts previously available permissions.
* An account is moved into a different organizational unit.
* An SCP is attached to an organization, OU, or account unexpectedly.
* An administrator assumes an SCP grants permissions.

### 🖆 Inspect Organizational Membership

```bash
aws organizations describe-organization
```

Inspect an account:

```bash
aws organizations describe-account \
  --account-id 123456789012
```

Inspect the account's parent:

```bash
aws organizations list-parents \
  --child-id 123456789012
```

### 🖆 List SCPs Attached to an Account

```bash
aws organizations list-policies-for-target \
  --target-id 123456789012 \
  --filter SERVICE_CONTROL_POLICY
```

List SCPs attached to an OU:

```bash
aws organizations list-policies-for-target \
  --target-id ou-abcd-12345678 \
  --filter SERVICE_CONTROL_POLICY
```

Inspect an SCP:

```bash
aws organizations describe-policy \
  --policy-id p-01234567
```

### 🖆 SCP Region Restriction Example

An organization might restrict actions to selected Regions.

Example policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyOutsideApprovedRegions",
      "Effect": "Deny",
      "NotAction": [
        "iam:*",
        "organizations:*",
        "route53:*",
        "support:*"
      ],
      "Resource": "*",
      "Condition": {
        "StringNotEquals": {
          "aws:RequestedRegion": [
            "ap-southeast-1",
            "ap-south-1"
          ]
        }
      }
    }
  ]
}
```

This example illustrates a Region restriction pattern. Exempted services and actions must be selected carefully because some services have global or cross-Region control-plane behavior.

### 🖆 SCP Troubleshooting Checklist

* Identify the affected account.
* Determine its organizational unit.
* Inspect SCPs attached to the account.
* Inspect SCPs attached to its parent OUs.
* Inspect policies inherited from the organization root.
* Check explicit deny statements.
* Check Region restrictions.
* Review recent organizational changes.

# 🗁 IAM Resource-Based Policy Problems

Resource-based policies are attached directly to supported AWS resources.

They define which principals can access the resource and what actions are permitted.

Common examples include:

* Amazon S3 bucket policies.
* AWS KMS key policies.
* Amazon SQS queue policies.
* Amazon SNS topic policies.
* Lambda function resource policies.
* Secrets Manager resource policies.

### 🖆 Common Resource Policy Problems

* Principal ARN is incorrect.
* Resource ARN is incorrect.
* Required action is missing.
* Explicit deny overrides an allow.
* Cross-account access is not correctly configured.
* A condition does not match the request.
* The resource policy conflicts with identity-based authorization requirements.

### 🖆 Inspect an S3 Bucket Policy

```bash
aws s3api get-bucket-policy \
  --bucket application-data
```

### 🖆 Inspect an SQS Queue Policy

```bash
aws sqs get-queue-attributes \
  --queue-url QUEUE_URL \
  --attribute-names Policy
```

### 🖆 Inspect a Lambda Resource Policy

```bash
aws lambda get-policy \
  --function-name application-handler
```

### 🖆 Understand Cross-Account Access

Suppose Account A owns an S3 bucket and Account B runs an application that needs to read objects.

The authorization design may require:

* An identity policy in Account B allowing the required S3 action.
* A bucket policy in Account A allowing the Account B principal.
* Appropriate permissions for any applicable KMS key.
* No applicable explicit deny or organizational restriction.

### 🖆 Cross-Account Access Architecture

```mermaid
flowchart TD
    A["Application in Account B"]
    B["IAM Role in Account B"]
    C["Identity Policy"]
    D["S3 Bucket in Account A"]
    E["Bucket Resource Policy"]
    F["Authorization Evaluation"]
    G["Object Access"]

    A --> B --> C
    B --> D
    D --> E
    C --> F
    E --> F
    F --> G
```

# 🗁 IAM PassRole Troubleshooting

`iam:PassRole` allows a principal to pass an IAM role to an AWS service when configuring or creating a resource.

It does not directly assume the role or provide its permissions to the caller.

### 🖆 Common PassRole Problems

* Caller lacks `iam:PassRole`.
* The policy references the wrong role ARN.
* The requested service is not permitted by a condition.
* The target role trust policy does not trust the AWS service.
* The caller is trying to pass an unintended role.

### 🖆 Example PassRole Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PassApplicationRoleToLambda",
      "Effect": "Allow",
      "Action": "iam:PassRole",
      "Resource": "arn:aws:iam::123456789012:role/LambdaExecutionRole",
      "Condition": {
        "StringEquals": {
          "iam:PassedToService": "lambda.amazonaws.com"
        }
      }
    }
  ]
}
```

### 🖆 PassRole Troubleshooting Procedure

1. Identify the principal creating the AWS resource.
2. Determine the role being passed.
3. Check the caller's `iam:PassRole` permission.
4. Verify the role ARN.
5. Inspect the `iam:PassedToService` condition, if present.
6. Inspect the role trust policy.
7. Verify the role has the required service permissions.

# 🗁 MFA Troubleshooting

Multi-Factor Authentication adds an additional authentication factor to AWS access.

MFA may be required for console access, privileged operations, or role assumption.

### 🖆 Common MFA Problems

* Incorrect one-time password.
* Incorrect device configuration.
* Device clock is out of synchronization.
* MFA device was replaced or lost.
* Policy condition requires MFA.
* Temporary session does not contain the expected MFA context.

### 🖆 Inspect User MFA Devices

```bash
aws iam list-mfa-devices \
  --user-name developer
```

### 🖆 Inspect Virtual MFA Devices

```bash
aws iam list-virtual-mfa-devices
```

### 🖆 Understand MFA Policy Conditions

Example policy statement requiring MFA for an operation:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Deny",
      "Action": "ec2:TerminateInstances",
      "Resource": "*",
      "Condition": {
        "BoolIfExists": {
          "aws:MultiFactorAuthPresent": "false"
        }
      }
    }
  ]
}
```

This illustrates an MFA-dependent authorization control. The exact condition behavior depends on the request context and credential type.

### 🖆 MFA Troubleshooting Checklist

* Confirm the correct IAM identity.
* Verify the registered MFA device.
* Check device time synchronization.
* Verify the MFA code.
* Inspect policy conditions.
* Check whether the current session contains MFA authentication context.
* Review temporary credential issuance and session configuration.

# 🗁 IAM Access Key Troubleshooting

Access keys are long-term credentials used to authenticate programmatic AWS API requests.

They consist of an access key ID and secret access key.

### 🖆 Common Access Key Problems

* Incorrect access key ID.
* Incorrect secret access key.
* Access key is inactive.
* Access key was deleted.
* Credentials are expired because they are temporary session credentials rather than long-term keys.
* AWS CLI is using a different profile.
* Environment variables override the intended profile.
* Application contains outdated credentials.

### 🖆 Inspect Access Key Metadata

```bash
aws iam list-access-keys \
  --user-name developer
```

### 🖆 Inspect Local AWS Credentials

```bash
aws configure list
```

Inspect environment variable names without printing their values:

```bash
env | grep '^AWS_'
```

### 🖆 Credential Provider Precedence

AWS SDKs and tools can obtain credentials from multiple sources, including:

* Environment variables.
* Shared credentials and configuration files.
* IAM Identity Center credentials.
* Web identity token providers.
* Container credential providers.
* EC2 instance profile credentials.
* Explicitly configured credential providers.

The exact credential resolution chain depends on the SDK and configuration.

### 🖆 Verify the Active Credentials

```bash
aws sts get-caller-identity
```

If the returned identity is unexpected, inspect the CLI profile, environment variables, and credential provider configuration.

### 🖆 Recommended Credential Practices

* Prefer IAM roles and temporary credentials.
* Avoid hardcoding credentials.
* Rotate long-term access keys when required.
* Deactivate unused keys.
* Never commit credentials to Git repositories.
* Use IAM Identity Center for workforce access where appropriate.
* Monitor access key activity.
* Remove credentials that are no longer needed.

# 🗁 IAM Policy Simulator Troubleshooting

The IAM Policy Simulator helps evaluate how policies affect authorization decisions.

It can help investigate whether a specific principal is permitted to perform an action on a resource.

### 🖆 Common Uses

* Test identity-based policy permissions.
* Evaluate specific actions and resources.
* Identify policy statements affecting a decision.
* Test conditions.
* Compare policy changes before applying them.

### 🖆 IAM Policy Simulator API

Use the simulator for a specific IAM user:

```bash
aws iam simulate-principal-policy \
  --policy-source-arn arn:aws:iam::123456789012:user/developer \
  --action-names s3:GetObject \
  --resource-arns arn:aws:s3:::application-data/example.txt
```

For a role:

```bash
aws iam simulate-principal-policy \
  --policy-source-arn arn:aws:iam::123456789012:role/ApplicationRole \
  --action-names s3:GetObject \
  --resource-arns arn:aws:s3:::application-data/example.txt
```

### 🖆 Understand Simulation Results

Possible evaluation decisions include:

| Decision | Meaning |
|---|---|
| allowed | The simulated request is allowed |
| explicitDeny | An applicable explicit deny exists |
| implicitDeny | No applicable allow was found |

The simulator has limitations and does not reproduce every aspect of live authorization, including all resource-based policy behavior, cross-account context, service-specific conditions, and runtime configuration. Confirm important decisions with controlled real requests and service-specific diagnostics.

# 🗁 CloudTrail IAM Troubleshooting

AWS CloudTrail records supported AWS API activity and can help investigate identity and permission problems.

It provides information about who performed an action, when it occurred, and which API operation was requested.

### 🖆 Common CloudTrail Investigations

* Identify failed API calls.
* Find the principal responsible for an operation.
* Investigate unauthorized activity.
* Trace IAM policy changes.
* Identify role assumption attempts.
* Review access key usage.
* Detect unexpected permission modifications.

### 🖆 Inspect Recent IAM Events

```bash
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventSource,AttributeValue=iam.amazonaws.com \
  --max-results 20
```

Search for AssumeRole events:

```bash
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=AssumeRole \
  --max-results 20
```

Search for access-denied errors:

```bash
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=ConsoleLogin \
  --max-results 20
```

The last example finds console sign-in events; inspect their event details to determine whether sign-in failed. It does not independently retrieve every possible authorization failure.

### 🖆 Important CloudTrail Event Fields

| Field | Description |
|---|---|
| eventTime | Time of the API event |
| eventSource | AWS service endpoint |
| eventName | API operation |
| awsRegion | AWS Region |
| sourceIPAddress | Source IP address |
| userIdentity | Identity associated with the request |
| requestParameters | Request parameters |
| responseElements | Response information |
| errorCode | Error identifier |
| errorMessage | Error details |

### 🖆 IAM Event Investigation Flow

```mermaid
flowchart TD
    A["Access or Permission Failure"]
    B["Identify Approximate Event Time"]
    C["Search CloudTrail Events"]
    D["Inspect User Identity"]
    E["Inspect Event Name and Resource"]
    F["Inspect Error Code and Message"]
    G["Review Relevant IAM Policies"]
    H["Correct Authorization Configuration"]
    I["Verify Operation"]

    A --> B --> C --> D --> E --> F --> G --> H --> I
```

# 🗁 AWS IAM Troubleshooting Tools

### 🖆 IAM Access Analyzer

IAM Access Analyzer helps identify resources shared with external principals and provides policy validation and policy-generation capabilities.

Useful capabilities include:

* External access findings.
* Unused access analysis.
* Policy validation.
* Policy generation from CloudTrail activity.
* Resource access analysis.

Example:

```bash
aws accessanalyzer list-analyzers
```

List findings:

```bash
aws accessanalyzer list-findings \
  --analyzer-arn ANALYZER_ARN
```

### 🖆 AWS STS

AWS Security Token Service provides temporary security credentials.

Useful commands:

```bash
aws sts get-caller-identity
```

```bash
aws sts assume-role \
  --role-arn ROLE_ARN \
  --role-session-name troubleshooting
```

### 🖆 IAM Credential Report

The IAM credential report provides information about IAM user credential status and rotation.

Generate a report:

```bash
aws iam generate-credential-report
```

Retrieve the report:

```bash
aws iam get-credential-report
```

### 🖆 IAM Policy Simulator

Use the simulator to evaluate selected policy decisions:

```bash
aws iam simulate-principal-policy \
  --policy-source-arn PRINCIPAL_ARN \
  --action-names s3:GetObject \
  --resource-arns RESOURCE_ARN
```

### 🖆 AWS Organizations

Use AWS Organizations commands to inspect account membership and SCP attachments.

```bash
aws organizations list-policies-for-target \
  --target-id 123456789012 \
  --filter SERVICE_CONTROL_POLICY
```

### 🖆 Troubleshooting Tool Comparison

| Tool | Primary Purpose |
|---|---|
| IAM Policy Simulator | Simulates policy evaluation |
| IAM Access Analyzer | Analyzes external access and policies |
| AWS STS | Inspects identity and issues temporary credentials |
| CloudTrail | Investigates API activity |
| IAM Credential Report | Reviews IAM user credentials |
| AWS Organizations | Inspects SCPs and account hierarchy |
| AWS CLI | Retrieves IAM and service configuration |

# 🗁 Practical IAM Troubleshooting Scenarios

### 🖆 Scenario: Developer Cannot List S3 Buckets

**Problem**

A developer executes:

```bash
aws s3 ls
```

The command returns an access-denied error.

**Investigation**

1. Run `aws sts get-caller-identity`.
2. Verify the expected IAM user or role.
3. Inspect attached identity policies.
4. Check whether `s3:ListAllMyBuckets` is allowed.
5. Inspect permissions boundaries.
6. Inspect SCPs.
7. Check for explicit deny statements.

**Possible Resolution**

Grant the required listing permission to the intended principal, subject to organizational and other authorization restrictions.

### 🖆 Scenario: EC2 Instance Cannot Access S3

**Problem**

An application running on EC2 cannot retrieve an S3 object.

**Investigation**

1. Verify the EC2 instance profile.
2. Identify the attached IAM role.
3. Inspect role permissions.
4. Verify the `s3:GetObject` action.
5. Check the object ARN.
6. Inspect the bucket policy.
7. Check KMS permissions if the object uses SSE-KMS.
8. Inspect SCPs and permissions boundaries.

**Possible Resolution**

Correct the instance role and applicable resource permissions.

### 🖆 Scenario: Lambda Cannot Write to CloudWatch Logs

**Problem**

A Lambda function executes but cannot create log streams or publish log events.

**Investigation**

1. Inspect the Lambda execution role.
2. Verify the role trust policy permits Lambda.
3. Inspect the attached permission policies.
4. Verify the required CloudWatch Logs actions.
5. Check whether a permissions boundary or SCP restricts access.

**Possible Resolution**

Attach an appropriate execution policy, such as the AWS-managed `AWSLambdaBasicExecutionRole`, or an equivalent least-privilege policy.

### 🖆 Scenario: AssumeRole Returns AccessDenied

**Problem**

An application cannot assume a role in another AWS account.

**Investigation**

1. Identify the caller account and principal.
2. Verify the target role ARN.
3. Inspect the caller identity policy.
4. Inspect the target role trust policy.
5. Check external ID requirements.
6. Check MFA requirements.
7. Inspect SCPs and other applicable restrictions.

**Possible Resolution**

Correct the caller permissions and target role trust relationship.

### 🖆 Scenario: IAM User Can Access EC2 but Cannot Terminate Instances

**Problem**

A user can describe and start instances but receives `AccessDenied` when terminating them.

**Investigation**

1. Inspect the identity policy.
2. Verify `ec2:TerminateInstances`.
3. Check the target resource ARN.
4. Inspect permissions boundaries.
5. Check SCPs.
6. Check conditions and explicit deny statements.

**Possible Resolution**

Grant the required termination permission only for the intended instances, if permitted by organizational controls.

### 🖆 Scenario: AWS CLI Uses the Wrong Identity

**Problem**

A developer expects to use a development role but API calls execute under a different account.

**Investigation**

1. Run `aws sts get-caller-identity`.
2. Run `aws configure list`.
3. Inspect available profiles.
4. Check environment variables.
5. Verify the selected role profile.
6. Inspect temporary credential expiration.

**Possible Resolution**

Select the intended profile and verify the resulting identity before performing operations.

# 🗁 Hands-on Labs

### 🖆 Lab: Diagnose an IAM Access Denied Error

**Objective**

Identify missing permissions and correct an authorization failure.

**Tasks**

1. Create a test IAM user or role.
2. Attach a limited policy.
3. Attempt an AWS API operation that is not permitted.
4. Record the error.
5. Inspect the attached policy.
6. Use the IAM Policy Simulator.
7. Add the required permission.
8. Repeat the operation.
9. Verify the resulting access.

**Expected Outcome**

Understand how identity policies affect AWS API authorization.

### 🖆 Lab: Troubleshoot IAM Role Assumption

**Objective**

Understand the relationship between identity permissions and role trust policies.

**Tasks**

1. Create two test IAM roles or use two test accounts.
2. Configure a target role trust policy.
3. Configure the caller's `sts:AssumeRole` permission.
4. Attempt role assumption.
5. Remove the required trust relationship.
6. Observe the failure.
7. Restore the trust relationship.
8. Assume the role successfully.
9. Verify the assumed identity using STS.

**Expected Outcome**

Understand IAM role trust and role-assumption authorization.

### 🖆 Lab: Investigate a Permissions Boundary

**Objective**

Understand how permissions boundaries limit identity-based permissions.

**Tasks**

1. Create a test IAM user.
2. Attach a policy allowing selected S3 operations.
3. Attach a permissions boundary allowing only a subset of those operations.
4. Test an allowed operation.
5. Test an operation excluded by the boundary.
6. Inspect the boundary policy.
7. Update the boundary in a controlled manner.
8. Retest both operations.

**Expected Outcome**

Understand the difference between granting permissions and setting maximum permissions.

### 🖆 Lab: Investigate SCP Restrictions

**Objective**

Understand organization-level permission restrictions.

**Tasks**

1. Use a dedicated AWS Organizations test environment.
2. Create or select a test member account.
3. Inspect the account's organizational hierarchy.
4. Review inherited SCPs.
5. Apply a controlled restriction to a test OU.
6. Attempt the restricted operation.
7. Inspect the authorization failure.
8. Review the SCP hierarchy.
9. Restore the intended organizational configuration.

**Expected Outcome**

Understand how SCPs constrain permissions across organizational accounts.

### 🖆 Lab: Investigate IAM Events Using CloudTrail

**Objective**

Trace permission failures and IAM changes through CloudTrail.

**Tasks**

1. Perform a controlled IAM policy modification.
2. Execute an AWS API operation that is denied.
3. Search CloudTrail for the relevant events.
4. Inspect the event identity.
5. Review event names and error details.
6. Identify the relevant policy change.
7. Document the cause.
8. Apply a controlled correction.
9. Verify the operation.

**Expected Outcome**

Understand how CloudTrail supports IAM incident investigation.

# 🗁 IAM Troubleshooting Best Practices

### 🖆 Follow Least Privilege

Grant only the permissions required for a specific responsibility.

Avoid broad permissions such as:

```json
{
  "Effect": "Allow",
  "Action": "*",
  "Resource": "*"
}
```

Use narrowly scoped actions, resources, and conditions whenever the service supports them.

### 🖆 Prefer Temporary Credentials

Use IAM roles and temporary credentials instead of embedding long-term access keys in applications.

Appropriate approaches include:

* EC2 instance profiles.
* Lambda execution roles.
* ECS task roles.
* EKS workload identity mechanisms.
* IAM Identity Center.
* Cross-account role assumption.

### 🖆 Monitor IAM Changes

Use CloudTrail to monitor important IAM activities, including:

* Policy creation and modification.
* Role creation and deletion.
* Trust policy changes.
* Access key creation.
* User and group modifications.
* Permission boundary changes.
* Role assumption activity.

### 🖆 Separate Trust and Permission Policies

A trust policy determines who can assume a role.

A permission policy determines what the assumed role can do.

Troubleshooting these as separate authorization layers makes role-assumption problems easier to isolate.

### 🖆 Document Authorization Changes

Maintain records of:

* Principal identity.
* Requested action.
* Target resource.
* Policy changes.
* Approval information.
* Expected access behavior.
* Verification results.

### 🖆 Avoid Broad Permission Changes

Do not solve an isolated access-denied error by granting administrator access.

Identify the exact denied action and resource, then correct the smallest relevant authorization configuration.

# 🗁 Knowledge Check

### 🖆 Conceptual Questions

1. What is AWS IAM?
2. What is the difference between authentication and authorization?
3. What is an IAM principal?
4. What is the difference between an IAM user and an IAM role?
5. What is an IAM trust policy?
6. What is an identity-based policy?
7. What is a resource-based policy?
8. What is an explicit deny?
9. What is a permissions boundary?
10. What is a Service Control Policy?
11. What is a session policy?
12. What is the purpose of `iam:PassRole`?
13. What is the difference between role trust and role permissions?
14. How does MFA affect policy evaluation?
15. What is IAM Access Analyzer?

### 🖆 Practical Questions

1. How would you troubleshoot an S3 `AccessDenied` error?
2. How would you identify which IAM identity the AWS CLI is using?
3. How would you investigate a failed `AssumeRole` request?
4. How would you determine whether a permissions boundary blocks an operation?
5. How would you inspect SCP restrictions?
6. How would you investigate an IAM policy resource ARN mismatch?
7. How would you troubleshoot a failed `iam:PassRole` operation?
8. How would you investigate an expired temporary credential?
9. How would you identify the principal responsible for an IAM policy change?
10. How would you troubleshoot cross-account access to an S3 bucket?

# 🗁 Summary

AWS IAM troubleshooting requires understanding identity, authentication, authorization, policies, role assumption, and organization-level permission controls.

Important troubleshooting areas include:

* IAM users and groups.
* IAM roles and trust policies.
* Identity-based policies.
* Resource-based policies.
* AccessDenied errors.
* Permissions boundaries.
* Service Control Policies.
* Session policies.
* MFA requirements.
* Access keys and temporary credentials.
* `iam:PassRole`.
* Cross-account access.
* IAM Policy Simulator.
* IAM Access Analyzer.
* AWS STS.
* IAM Credential Reports.
* CloudTrail investigations.

A reliable IAM troubleshooting process starts by identifying the actual principal, requested action, and target resource. Then inspect every applicable authorization layer, identify the exact restriction, and apply the smallest permission change necessary.
