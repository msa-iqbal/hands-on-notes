# AWS IAM Roles

AWS Identity and Access Management (IAM) roles are identities that provide temporary security credentials to trusted entities.

Unlike IAM users, roles do not have permanent passwords or long-term access keys associated with them. An authorized entity assumes a role and receives temporary credentials that allow it to perform permitted AWS actions.

IAM roles are commonly used for:

* Applications running on Amazon EC2.
* AWS Lambda functions accessing other AWS services.
* Users accessing multiple AWS accounts.
* Cross-account access between AWS environments.
* Federated users authenticating through external identity providers.
* CI/CD pipelines deploying applications to AWS.

IAM roles are an essential part of secure AWS architecture because they support temporary credentials and reduce dependence on long-term access keys.

# 🗁 What Is an IAM Role?

An IAM role is an AWS identity with a set of permissions that can be assumed by an authorized principal.

A role contains two important policy concepts:

* **Trust policy:** Defines which principals are allowed to assume the role.
* **Permissions policies:** Define which AWS actions the role can perform after it is assumed.

For example, an EC2 instance might assume a role that allows it to read objects from a specific Amazon S3 bucket.

```mermaid
flowchart TD
    A["EC2 Instance"] --> B["Assume IAM Role"]
    B --> C["Temporary Security Credentials"]
    C --> D["IAM Role Permissions"]
    D --> E["Amazon S3"]
    E --> F["Read Authorized Objects"]
```

# 🗁 IAM Roles Versus IAM Users

| Feature | IAM user | IAM role |
|---|---|---|
| Identity type | Persistent account identity | Assumable identity |
| Long-term password | Can have one | No |
| Long-term access keys | Can have them | No |
| Credentials | User credentials | Temporary credentials |
| Authentication | User authentication | Role assumption |
| Typical use | Account-level identity | Applications, workloads, and delegated access |
| Permission assignment | Direct policies and groups | Role-attached policies |

A role is not a replacement for every IAM user. It is particularly useful when an application, service, or trusted identity needs temporary access to AWS resources.

# 🗁 IAM Role Architecture

The role-assumption process involves a principal, a trust policy, and temporary security credentials.

```mermaid
sequenceDiagram
    participant P as Trusted Principal
    participant S as AWS STS
    participant R as IAM Role
    participant A as AWS Resource

    P->>S: Request AssumeRole
    S->>R: Evaluate Trust Policy
    R-->>S: Allow or Deny
    S-->>P: Temporary Credentials
    P->>A: Request AWS Action
    A->>A: Evaluate Role Permissions
    A-->>P: Allow or Deny
```

AWS Security Token Service (STS) issues temporary security credentials when the role-assumption request is authorized.

# 🗁 Components of an IAM Role

An IAM role typically includes:

| Component | Purpose |
|---|---|
| Role name | Identifies the role |
| Trust policy | Defines who can assume the role |
| Permissions policies | Define allowed and denied actions |
| Maximum session duration | Limits the maximum role session duration |
| Permissions boundary | Optionally limits the permissions the role can receive |
| Tags | Store metadata for organization and access control |

The trust policy and permissions policies serve different purposes. A principal must be trusted to assume a role, and the resulting session must have permission to perform the requested actions.

# 🗁 Trust Policy

A trust policy is a resource-based policy attached to an IAM role.

It identifies the principals allowed to assume the role and the conditions under which they may do so.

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

In this example:

* `Effect` specifies whether the statement allows or denies the request.
* `Principal` identifies the trusted AWS service.
* `Action` specifies the role-assumption operation.
* `sts:AssumeRole` allows the EC2 service principal to assume the role.

A trust policy does not grant access to S3, EC2, or other application resources. Those permissions must be defined separately.

# 🗁 Permissions Policy

A permissions policy determines which actions an assumed role session can perform.

For example, the following policy allows reading objects from one S3 bucket:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject"
      ],
      "Resource": "arn:aws:s3:::company-documents/*"
    }
  ]
}
```

This policy allows object retrieval from the specified bucket's objects. It does not automatically grant permission to list the bucket or modify its contents.

# 🗁 Creating an IAM Role

IAM roles can be created through the AWS Management Console or AWS CLI.

**Using the AWS Management Console**

1. Open the IAM service.
2. Navigate to **Roles**.
3. Select **Create role**.
4. Choose the trusted entity type.
5. Configure the trusted principal.
6. Attach the required permissions policies.
7. Enter a role name and description.
8. Review the configuration.
9. Create the role.

**Using AWS CLI**

Create a trust policy file named `ec2-trust-policy.json`:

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

Create the role:

```bash
aws iam create-role \
  --role-name EC2S3ReadRole \
  --assume-role-policy-document file://ec2-trust-policy.json
```

Verify the role:

```bash
aws iam get-role \
  --role-name EC2S3ReadRole
```

List IAM roles:

```bash
aws iam list-roles
```

# 🗁 Attaching Permissions to a Role

Attach an AWS-managed policy:

```bash
aws iam attach-role-policy \
  --role-name EC2S3ReadRole \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess
```

List attached policies:

```bash
aws iam list-attached-role-policies \
  --role-name EC2S3ReadRole
```

Detach a policy:

```bash
aws iam detach-role-policy \
  --role-name EC2S3ReadRole \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess
```

For production workloads, a narrowly scoped custom policy is generally preferable to a broad managed policy.

# 🗁 Assuming an IAM Role

An authorized principal can assume a role using AWS STS.

Example:

```bash
aws sts assume-role \
  --role-arn arn:aws:iam::123456789012:role/EC2S3ReadRole \
  --role-session-name S3ReadSession
```

The response contains temporary credentials:

* `AccessKeyId`
* `SecretAccessKey`
* `SessionToken`
* `Expiration`

These credentials are temporary and must be used together.

For example, temporary credentials can be supplied to an AWS CLI environment:

```bash
export AWS_ACCESS_KEY_ID="TEMPORARY_ACCESS_KEY"
export AWS_SECRET_ACCESS_KEY="TEMPORARY_SECRET_KEY"
export AWS_SESSION_TOKEN="TEMPORARY_SESSION_TOKEN"
```

Verify the assumed identity:

```bash
aws sts get-caller-identity
```

For interactive use, SDK applications, and automated workloads, prefer supported credential providers and role profiles instead of manually copying credentials into environment variables.

# 🗁 IAM Role Session Duration

An IAM role session has a limited duration.

The default maximum session duration for an IAM role is one hour. The role's configured maximum can be increased up to 12 hours.

The actual session duration depends on the role-assumption method and request parameters. Some role-chaining scenarios have a one-hour maximum.

Specify a session duration when assuming a role:

```bash
aws sts assume-role \
  --role-arn arn:aws:iam::123456789012:role/EC2S3ReadRole \
  --role-session-name S3ReadSession \
  --duration-seconds 3600
```

Temporary credentials expire automatically. Applications must obtain new credentials when their sessions expire.

# 🗁 EC2 Instance Roles

Applications running on EC2 instances often need access to AWS services.

For example, an application might need to download configuration files from S3 or publish messages to SQS.

Instead of storing permanent access keys on the instance, assign an IAM role through an EC2 instance profile.

An instance profile is the container used by EC2 to associate an IAM role with an instance.

```mermaid
flowchart TD
    A["EC2 Instance"] --> B["Instance Profile"]
    B --> C["IAM Role"]
    C --> D["Temporary Credentials"]
    D --> E["Application"]
    E --> F["Amazon S3"]
    E --> G["Amazon SQS"]
```

Create an instance profile:

```bash
aws iam create-instance-profile \
  --instance-profile-name EC2S3Profile
```

Add the role to the profile:

```bash
aws iam add-role-to-instance-profile \
  --instance-profile-name EC2S3Profile \
  --role-name EC2S3ReadRole
```

Associate the instance profile with an EC2 instance:

```bash
aws ec2 associate-iam-instance-profile \
  --instance-id i-0123456789abcdef0 \
  --iam-instance-profile Name=EC2S3Profile
```

Verify the association:

```bash
aws ec2 describe-iam-instance-profile-associations
```

EC2 applications can obtain temporary credentials through the instance metadata service when the instance is configured correctly.

# 🗁 Lambda Execution Roles

AWS Lambda functions use execution roles to access AWS resources.

For example, a Lambda function might:

* Read objects from S3.
* Write logs to CloudWatch Logs.
* Retrieve configuration from Systems Manager Parameter Store.
* Read messages from an SQS queue.

The Lambda execution role must trust the Lambda service.

Example trust policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "lambda.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

A basic Lambda logging policy can be attached using the AWS-managed policy:

```bash
aws iam attach-role-policy \
  --role-name LambdaExecutionRole \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
```

When creating or configuring a Lambda function, specify the execution role ARN.

The role's permissions determine which AWS operations the function can perform.

# 🗁 Cross-Account IAM Roles

Cross-account roles allow a principal in one AWS account to access resources in another account without creating permanent IAM users in the target account.

For example:

* Account A contains development workloads.
* Account B contains shared infrastructure.
* A developer in Account A needs approved access to resources in Account B.

The target account creates a role that trusts an authorized principal from Account A.

```mermaid
flowchart TD
    subgraph A["Account A"]
        U["Developer Identity"]
    end

    subgraph B["Account B"]
        R["Cross-Account IAM Role"]
        P["Role Permissions"]
        S["AWS Resources"]
    end

    U -->|"AssumeRole"| R
    R --> P
    P --> S
```

Example trust policy in Account B:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::111122223333:root"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

Here, `111122223333` represents Account A.

The account principal in this example establishes trust at the account level. The trusted account must also authorize the calling principal to assume the role. Additional conditions can restrict access to particular users, roles, or other approved principals.

The caller can assume the role:

```bash
aws sts assume-role \
  --role-arn arn:aws:iam::444455556666:role/SharedInfrastructureRole \
  --role-session-name CrossAccountSession
```

The caller receives temporary credentials for the target account's role session.

# 🗁 Web Identity Federation

Web identity federation allows an application or user authenticated through an external identity provider to obtain temporary AWS credentials.

Common identity providers include:

* Amazon Cognito.
* Google.
* Other supported OpenID Connect (OIDC) providers.

The application obtains an identity token from its identity provider and exchanges it for temporary AWS credentials through AWS STS.

```mermaid
sequenceDiagram
    participant U as User
    participant I as Identity Provider
    participant A as Application
    participant S as AWS STS
    participant R as IAM Role

    U->>I: Authenticate
    I-->>A: Identity Token
    A->>S: AssumeRoleWithWebIdentity
    S->>R: Evaluate Trust Policy
    R-->>S: Trust Decision
    S-->>A: Temporary Credentials
    A->>A: Access Authorized AWS Resources
```

The IAM role trust policy must be configured for the appropriate identity provider and token conditions.

# 🗁 OIDC and CI/CD Workloads

Modern CI/CD systems can use OIDC federation to access AWS without storing permanent AWS access keys in pipeline secrets.

A typical workflow is:

1. A CI/CD job starts.
2. The CI/CD platform issues an OIDC identity token.
3. The job requests temporary AWS credentials.
4. AWS validates the token against the configured identity provider.
5. AWS evaluates the role trust policy and conditions.
6. STS returns temporary credentials.
7. The pipeline uses those credentials to deploy resources.

This pattern is commonly used with external CI/CD platforms such as GitHub Actions.

Trust policies should restrict the permitted OIDC audience and subject claims so that only the intended repository, branch, environment, or workflow can assume the role.

# 🗁 Role Chaining

Role chaining occurs when an assumed role session assumes another IAM role.

For example:

```mermaid
flowchart TD
    A["IAM User or Workload"] --> B["Assume Role A"]
    B --> C["Temporary Role A Session"]
    C --> D["Assume Role B"]
    D --> E["Temporary Role B Session"]
    E --> F["Target AWS Resources"]
```

Role chaining can support multi-account architectures and delegated administrative workflows.

However, chained role sessions have a maximum duration of one hour. Trust relationships and permissions must be configured correctly at each step.

# 🗁 IAM Role Tags

IAM roles support tags for identification, organization, automation, and attribute-based access control.

Example:

```bash
aws iam tag-role \
  --role-name EC2S3ReadRole \
  --tags \
    Key=Environment,Value=Production \
    Key=Team,Value=Platform
```

List role tags:

```bash
aws iam list-role-tags \
  --role-name EC2S3ReadRole
```

Tags can also be used in policy conditions where appropriate. Protect tag-management permissions because changing security-relevant tags can affect authorization decisions in tag-based access-control designs.

# 🗁 Monitoring IAM Role Activity

AWS CloudTrail records supported API activity, including role-assumption events.

Useful events include:

* `AssumeRole`
* `AssumeRoleWithWebIdentity`
* `AssumeRoleWithSAML`

Reviewing these events helps administrators identify:

* Which principal assumed a role.
* Which role was assumed.
* When the request occurred.
* Whether the request succeeded.
* Which source and session context were associated with the event.

Example CLI query for recent role-assumption events:

```bash
aws cloudtrail lookup-events \
  --lookup-attributes \
    AttributeKey=EventName,AttributeValue=AssumeRole \
  --max-results 20
```

For security monitoring, configure suitable CloudTrail trails, retention, and alerting rather than relying only on short-term event lookup results.

# 🗁 Common IAM Role Problems

| Problem | Possible cause | Resolution |
|---|---|---|
| `AccessDenied` when assuming a role | Trust policy does not authorize the principal | Review the role trust policy |
| `AccessDenied` when accessing a resource | Role permissions are insufficient | Review attached and applicable policies |
| EC2 application cannot access S3 | Missing role, instance profile, or S3 permissions | Verify the instance profile and role configuration |
| Lambda cannot write logs | Execution role lacks logging permissions | Attach an appropriate logging policy |
| Cross-account assumption fails | Target trust or source permissions are missing | Review both accounts |
| Credentials expire | Role session reached its expiration | Refresh credentials |
| OIDC role assumption fails | Token claims or trust conditions do not match | Inspect issuer, audience, and subject conditions |

# 🗁 Best Practices

* Prefer IAM roles for AWS workloads instead of storing permanent access keys.
* Use narrowly scoped trust policies.
* Apply least-privilege permissions to roles.
* Restrict cross-account trust to explicitly authorized principals.
* Use OIDC federation for supported external CI/CD workflows.
* Configure appropriate role session durations.
* Monitor role assumptions using CloudTrail.
* Use temporary credentials rather than embedding credentials in applications.
* Protect permissions that modify trust policies and role permissions.
* Use tags consistently for governance and access-control designs.
* Review unused and overly permissive roles.
* Avoid wildcard principals in trust policies unless the associated conditions provide an intentional and sufficiently restrictive security boundary.

# 🗁 Practical Exercise

Create an IAM role that allows an EC2 instance to read objects from a specific S3 bucket.

**Exercise requirements**

1. Create an EC2 trust policy.
2. Create an IAM role named `EC2S3ReadRole`.
3. Create a custom S3 read policy.
4. Attach the policy to the role.
5. Create an EC2 instance profile.
6. Add the role to the instance profile.
7. Associate the profile with an EC2 instance.
8. Verify that the application can retrieve authorized objects.
9. Confirm that unauthorized operations are denied.

**Verification commands**

```bash
aws iam get-role \
  --role-name EC2S3ReadRole
```

```bash
aws iam list-attached-role-policies \
  --role-name EC2S3ReadRole
```

```bash
aws iam get-instance-profile \
  --instance-profile-name EC2S3Profile
```

```bash
aws sts get-caller-identity
```

Run the final command from the configured EC2 environment to verify the identity being used by the workload.

# 🗁 Knowledge Check

1. What is an AWS IAM role?
2. How does an IAM role differ from an IAM user?
3. What is the purpose of a trust policy?
4. What is the difference between a trust policy and a permissions policy?
5. What service issues temporary AWS credentials?
6. What is an EC2 instance profile?
7. Why do Lambda functions need execution roles?
8. What is cross-account role assumption?
9. What is web identity federation?
10. What is role chaining?
11. Why are temporary credentials preferable to long-term access keys for workloads?
12. Which AWS service can be used to audit role-assumption events?

# 🗁 Summary

AWS IAM roles provide temporary security credentials to authorized users, applications, AWS services, and federated identities.

They are central to secure AWS access management because they reduce dependence on permanent credentials and support controlled delegation.

Key concepts:

* Trust policies define who can assume a role.
* Permissions policies define what the role session can do.
* AWS STS issues temporary security credentials.
* EC2 instance profiles associate roles with EC2 instances.
* Lambda execution roles authorize function access to AWS services.
* Cross-account roles enable controlled access between AWS accounts.
* OIDC federation supports temporary access for external workloads.
* CloudTrail provides visibility into supported role-assumption activity.

IAM roles are a foundational mechanism for building secure, scalable, and multi-account AWS architectures.
