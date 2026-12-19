# AWS IAM Permissions

AWS IAM permissions define which actions an identity can perform on AWS resources. They are the foundation of authorization in AWS and determine whether users, groups, roles, and federated identities can access services and resources.

Permissions are expressed through IAM policies, but effective access is determined by more than a single policy. AWS evaluates applicable identity-based policies, resource-based policies, permissions boundaries, session policies, service control policies, and other authorization controls depending on the request.

Understanding how permissions are granted, restricted, inherited, and evaluated is essential for designing secure AWS environments.

# 🗁 Learning Objectives

By the end of this document, you should understand:

* How AWS permissions work.
* The relationship between authentication and authorization.
* How permissions are assigned to IAM identities.
* How AWS evaluates permission requests.
* The difference between implicit and explicit denial.
* How permissions boundaries and session policies restrict access.
* How cross-account permissions work.
* How to troubleshoot access-denied errors.
* How to implement least-privilege access.

# 🗁 What Are IAM Permissions?

IAM permissions define whether a principal can perform an action on a resource.

A principal can be:

* An IAM user.
* An IAM role.
* An AWS service acting through an authorized role.
* A federated identity.
* Another supported AWS principal.

For example, an application role might have permission to retrieve objects from an S3 bucket.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::application-files/*"
    }
  ]
}
```

This policy grants permission to retrieve objects from the specified bucket. It does not automatically grant permission to list the bucket or upload objects.

# 🗁 Authentication vs Authorization

Authentication and authorization are separate security processes.

**Authentication** establishes the identity of a requester.

**Authorization** determines what that authenticated identity is allowed to do.

| Concept | Purpose | AWS example |
|---|---|---|
| Authentication | Verify identity | Sign in with IAM credentials |
| Authorization | Evaluate permissions | Allow `s3:GetObject` |
| Identity | Represent requester | IAM user or role |
| Permission | Define allowed operation | Read an S3 object |

Example workflow:

```mermaid
flowchart TD
    A["Application or User"] --> B["Authenticate"]
    B --> C{"Identity verified?"}
    C -->|No| D["Authentication rejected"]
    C -->|Yes| E["Request AWS action"]
    E --> F["Evaluate permissions"]
    F --> G{"Authorized?"}
    G -->|No| H["Access denied"]
    G -->|Yes| I["Perform requested action"]
```

Successful authentication does not automatically grant access to AWS resources.

# 🗁 How Permissions Are Assigned

Permissions can be assigned through different IAM mechanisms.

### 🖆 User Permissions

Policies can be attached directly to an IAM user.

Example:

```bash
aws iam attach-user-policy \
  --user-name Developer \
  --policy-arn arn:aws:iam::111122223333:policy/DeveloperS3ReadOnly
```

This grants the user the permissions defined by the attached policy, subject to other applicable authorization controls.

### 🖆 Group Permissions

Policies attached to an IAM group apply to its member users.

```bash
aws iam attach-group-policy \
  --group-name Developers \
  --policy-arn arn:aws:iam::111122223333:policy/DeveloperS3ReadOnly
```

Group-based permissions simplify access management when multiple users need the same permissions.

### 🖆 Role Permissions

Policies attached to an IAM role define the permissions available through sessions of that role.

```bash
aws iam attach-role-policy \
  --role-name ApplicationRole \
  --policy-arn arn:aws:iam::111122223333:policy/ApplicationS3ReadOnly
```

Applications and AWS services can assume appropriately configured roles and receive temporary credentials.

### 🖆 Resource-Based Permissions

A resource-based policy can grant a principal access directly to a resource.

For example, an S3 bucket policy can authorize an external account's role to read objects.

The principal may still require additional permissions depending on the authorization model and account relationship.

# 🗁 Identity-Based vs Resource-Based Permissions

| Feature | Identity-based policy | Resource-based policy |
|---|---|---|
| Attached to | User, group, or role | Supported AWS resource |
| Defines | Actions an identity can perform | Principals that can access a resource |
| Principal element | Normally absent | Normally required |
| Example | IAM role policy | S3 bucket policy |
| Common purpose | Assign permissions to identities | Control access to resources |

Both policy types can participate in the authorization of the same request.

# 🗁 AWS Permission Evaluation

AWS evaluates applicable authorization policies when a principal requests an operation.

The general evaluation principles are:

* An explicit deny overrides an allow.
* An applicable allow is required.
* An implicit deny applies when no applicable allow exists.
* Additional policy controls may restrict the resulting permissions.

A simplified model:

```mermaid
flowchart TD
    A["AWS API Request"] --> B["Identify Principal and Resource"]
    B --> C["Collect Applicable Policies"]
    C --> D{"Explicit Deny?"}
    D -->|Yes| E["Deny Request"]
    D -->|No| F["Evaluate Applicable Allows"]
    F --> G{"Required Allow Exists?"}
    G -->|No| H["Implicit Deny"]
    G -->|Yes| I["Evaluate Permission Restrictions"]
    I --> J{"All Applicable Controls Permit?"}
    J -->|No| E
    J -->|Yes| K["Allow Request"]
```

This is a conceptual model. The precise evaluation rules vary by principal type and authorization scenario.

# 🗁 Explicit Deny

An explicit deny is a policy statement containing:

```json
{
  "Effect": "Deny",
  "Action": "s3:DeleteObject",
  "Resource": "arn:aws:s3:::application-files/*"
}
```

It explicitly prohibits the specified operation on the matching resources.

An explicit deny takes precedence over an applicable allow.

For example, one policy might allow an application to manage S3 objects, while another explicitly denies object deletion.

The deletion request remains denied.

# 🗁 Implicit Deny

An implicit deny occurs when no applicable policy explicitly allows the requested operation.

For example, an identity has permission to retrieve objects but has no permission to upload them.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::application-files/*"
    }
  ]
}
```

The following operations have different results:

| Action | Result under this policy |
|---|---|
| `s3:GetObject` | Allowed |
| `s3:PutObject` | Implicitly denied |
| `s3:DeleteObject` | Implicitly denied |
| `s3:ListBucket` | Implicitly denied |

An implicit deny is not a separate deny statement. It is the default outcome when no applicable allow exists.

# 🗁 Policy Combination and Permission Restrictions

An identity may be affected by several policies simultaneously.

For example:

```mermaid
flowchart TD
    A["IAM Role Session"] --> B["Identity-Based Policies"]
    A --> C["Permissions Boundary"]
    A --> D["Session Policy"]
    A --> E["Resource-Based Policy"]
    A --> F["Organization SCP"]
    B --> G["Authorization Evaluation"]
    C --> G
    D --> G
    E --> G
    F --> G
    G --> H["Effective Access Decision"]
```

Each control has its own evaluation semantics. They should not all be treated as interchangeable allow policies.

### 🖆 Identity-Based Policies

Identity-based policies grant permissions to IAM users, groups, and roles.

They are commonly used to define the operations a principal can perform.

### 🖆 Permissions Boundaries

A permissions boundary establishes the maximum permissions that an identity-based policy can grant to an IAM user or role.

A boundary does not grant permissions by itself.

For example:

* An identity policy allows S3 access and EC2 access.
* A permissions boundary permits only S3 access.
* The effective identity-based permission set is restricted to the boundary's allowed scope.

Conceptually:

```text
Identity-Based Permissions
        INTERSECT
Permissions Boundary
        =
Effective Identity-Based Permissions
```

The complete authorization decision can still be affected by resource policies and other controls.

### 🖆 Session Policies

A session policy can restrict permissions for a role session or federated session.

It is passed when obtaining temporary credentials through supported STS operations.

A session policy does not grant additional permissions beyond the permissions available to the session.

### 🖆 Service Control Policies

Service control policies (SCPs) are AWS Organizations policies that define maximum available permissions for member accounts.

They do not grant permissions by themselves.

An SCP can prevent an account from using a service even when an IAM identity policy allows that service.

SCPs do not apply to the AWS Organizations management account in the same way they apply to member accounts.

### 🖆 Resource-Based Policies

Resource-based policies define access directly on supported resources.

They are particularly important for cross-account access.

Their interaction with identity policies depends on the principal type and whether the request is same-account or cross-account.

# 🗁 Permissions Boundaries in Practice

Consider a development team that can create IAM roles but must not grant those roles unrestricted permissions.

A permissions boundary can restrict the maximum permissions that newly created roles may receive.

Create a boundary policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowSelectedDevelopmentServices",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:ListBucket",
        "ec2:DescribeInstances",
        "logs:DescribeLogGroups"
      ],
      "Resource": "*"
    }
  ]
}
```

Attach it to a role:

```bash
aws iam put-role-permissions-boundary \
  --role-name DeveloperCreatedRole \
  --permissions-boundary \
  arn:aws:iam::111122223333:policy/DeveloperBoundary
```

Inspect the role:

```bash
aws iam get-role \
  --role-name DeveloperCreatedRole
```

The role's identity policies cannot expand its effective identity-based permissions beyond the boundary.

A production boundary should use resource-level permissions where supported and should be designed around the exact actions the team needs.

# 🗁 Cross-Account Permissions

Cross-account access allows a principal in one AWS account to access resources in another account.

A common pattern uses an IAM role in the target account.

Example architecture:

```mermaid
flowchart TD
    A["Source Account"] --> B["Source IAM Principal"]
    B --> C["AssumeRole Request"]
    C --> D["Target Account"]
    D --> E["Target IAM Role"]
    E --> F["Trust Policy"]
    E --> G["Permissions Policy"]
    G --> H["Target AWS Resources"]
```

The target role's trust policy identifies which principals may assume the role.

Its permissions policies define what the resulting role session can do.

For example, a target account role might trust a specific source account role:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::111122223333:role/SourceApplicationRole"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

The source principal also needs permission to call `sts:AssumeRole` on the target role.

The target role's permissions policy then determines the operations available to the assumed session.

# 🗁 Service Permissions

AWS services often require permissions to interact with other AWS resources.

For example, an EC2 application might need to read an S3 object.

A secure design uses an IAM role attached to the EC2 instance through an instance profile.

```mermaid
flowchart TD
    A["EC2 Instance"] --> B["Instance Profile"]
    B --> C["IAM Role"]
    C --> D["S3 Read Policy"]
    D --> E["Application S3 Bucket"]
    A --> F["AWS SDK"]
    F --> G["Temporary Credentials"]
    G --> E
```

The application retrieves temporary credentials through the instance metadata service and uses them to call AWS APIs.

Avoid embedding long-term IAM access keys in application source code or configuration files.

# 🗁 AWS STS and Temporary Permissions

AWS Security Token Service (STS) provides temporary security credentials.

Temporary credentials commonly include:

* Access key ID.
* Secret access key.
* Session token.
* Expiration time.

Example:

```bash
aws sts assume-role \
  --role-arn arn:aws:iam::111122223333:role/ApplicationRole \
  --role-session-name ApplicationSession
```

The response includes temporary credentials.

These credentials can be used to perform actions permitted by the role session, subject to applicable restrictions.

Temporary credentials reduce the need for long-lived access keys and are a core part of role-based AWS security.

# 🗁 Permission Troubleshooting

Access-denied errors can result from missing permissions, explicit denies, incorrect resource ARNs, or additional authorization controls.

A systematic troubleshooting process helps isolate the cause.

### 🖆 Step 1: Identify the Principal

Determine which identity made the request.

```bash
aws sts get-caller-identity
```

This returns the caller's account, ARN, and user ID.

### 🖆 Step 2: Identify the Requested Action

Determine the exact API operation that failed.

Examples:

```text
s3:GetObject
s3:PutObject
ec2:StartInstances
dynamodb:GetItem
```

The required action may differ from the operation's informal description.

### 🖆 Step 3: Inspect Attached Policies

For a user:

```bash
aws iam list-attached-user-policies \
  --user-name Developer
```

For a role:

```bash
aws iam list-attached-role-policies \
  --role-name ApplicationRole
```

For a group:

```bash
aws iam list-attached-group-policies \
  --group-name Developers
```

Inspect inline policies as well:

```bash
aws iam list-user-policies \
  --user-name Developer
```

```bash
aws iam list-role-policies \
  --role-name ApplicationRole
```

### 🖆 Step 4: Inspect the Permissions Boundary

```bash
aws iam get-role \
  --role-name ApplicationRole
```

Check whether a permissions boundary is configured.

For users:

```bash
aws iam get-user \
  --user-name Developer
```

### 🖆 Step 5: Inspect Resource Policies

If the request targets an S3 bucket, inspect its bucket policy:

```bash
aws s3api get-bucket-policy \
  --bucket application-files
```

Also investigate relevant resource policies for other services.

### 🖆 Step 6: Check Organization Restrictions

If the account belongs to AWS Organizations, inspect applicable SCPs.

An organization-level restriction can block an action even when the identity has an allow policy.

### 🖆 Step 7: Simulate the Permission

```bash
aws iam simulate-principal-policy \
  --policy-source-arn arn:aws:iam::111122223333:role/ApplicationRole \
  --action-names s3:GetObject \
  --resource-arns arn:aws:s3:::application-files/example.txt
```

Review the evaluation decision and matched statements.

The simulator may not reproduce all service-specific and cross-account authorization behavior, so use it as one diagnostic tool rather than the only source of truth.

### 🖆 Step 8: Review CloudTrail

CloudTrail records supported AWS API activity.

Use it to investigate:

* The principal that made the request.
* The API operation.
* The target resource.
* The request time.
* The error code and message.

Example lookup:

```bash
aws cloudtrail lookup-events \
  --lookup-attributes \
  AttributeKey=EventName,AttributeValue=GetObject
```

CloudTrail event availability and detail vary by service and event type.

# 🗁 Common Permission Errors

| Error or symptom | Possible cause |
|---|---|
| `AccessDenied` | Missing allow or explicit deny |
| `AccessDeniedException` | Service authorization failure |
| `UnauthorizedOperation` | Missing permission for an EC2 operation |
| `not authorized to perform` | Missing action permission or applicable restriction |
| S3 `AccessDenied` | Identity policy, bucket policy, KMS, or organization restriction |
| Role assumption fails | Trust policy or `sts:AssumeRole` permission issue |

The exact cause should be determined from the full error message and authorization context.

# 🗁 Least-Privilege Permissions

Least privilege means granting only the permissions required to perform a defined responsibility.

For example, an application that reads files from one S3 bucket should not automatically receive full S3 administration permissions.

A practical least-privilege workflow:

```mermaid
flowchart TD
    A["Identify Workload"] --> B["List Required Operations"]
    B --> C["Identify Required Resources"]
    C --> D["Create Narrow Policy"]
    D --> E["Validate Policy"]
    E --> F["Test Application"]
    F --> G{"Required Operations Work?"}
    G -->|No| H["Investigate Missing Permission"]
    H --> D
    G -->|Yes| I["Deploy and Monitor"]
    I --> J["Review and Reduce Permissions"]
```

Useful practices:

* Define permissions by application responsibility.
* Restrict access to specific resource ARNs.
* Avoid wildcard actions unless necessary.
* Separate development and production permissions.
* Use IAM roles for workloads.
* Apply permissions boundaries where delegated administration requires them.
* Review access periodically.
* Remove permissions that are no longer required.

# 🗁 Practical Exercise

Create a permission model for a small application.

Requirements:

* An application role can read objects from one S3 bucket.
* The role cannot upload or delete objects.
* A developer group can inspect EC2 instances.
* Developers cannot administer IAM.
* A permissions boundary limits a delegated role to approved services.

Tasks:

1. Create an S3 read-only customer managed policy.
2. Attach it to an application role.
3. Create an EC2 inspection policy.
4. Attach it to a developer group.
5. Create a permissions boundary.
6. Attach the boundary to a delegated role.
7. Use the IAM Policy Simulator to test allowed and denied operations.
8. Inspect the effective permissions and document any restrictions.

# 🗁 Knowledge Check

1. What is the difference between authentication and authorization?
2. What is the difference between explicit deny and implicit deny?
3. Does a permissions boundary grant permissions by itself?
4. What is the purpose of a session policy?
5. What role do SCPs play in AWS Organizations?
6. How does a resource-based policy differ from an identity-based policy?
7. What is the purpose of AWS STS?
8. Why does cross-account role assumption require a trust policy?
9. Which command identifies the AWS principal making the current request?
10. Why should permission troubleshooting include resource policies and organization restrictions?

# 🗁 Summary

AWS IAM permissions determine which actions principals can perform on AWS resources. Permissions are granted through identity-based and resource-based policies and are evaluated alongside applicable restrictions.

Explicit denies override allows, while missing applicable allows result in implicit denial. Permissions boundaries, session policies, and service control policies can restrict access further.

Secure permission management requires least privilege, reusable policies, role-based access for workloads, careful cross-account trust configuration, and systematic troubleshooting.
