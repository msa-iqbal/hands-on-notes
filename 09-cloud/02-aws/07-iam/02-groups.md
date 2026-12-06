# AWS IAM Groups

AWS Identity and Access Management (IAM) groups are collections of IAM users. They simplify permission management by allowing administrators to assign permissions to multiple users through a shared group.

Instead of attaching the same policies to individual users, administrators can place users into groups and attach policies to those groups.

For example, an organization might create:

* `Developers` for software development teams.
* `Administrators` for authorized infrastructure administrators.
* `Auditors` for users who review AWS resources.
* `Support` for technical support personnel.

IAM groups help implement consistent access control and reduce administrative overhead.

# 🗁 What Is an IAM Group?

An IAM group is an identity-management container for IAM users.

A group can contain multiple users, and a user can belong to multiple groups. A group cannot contain another group.

IAM groups are used to organize users according to their responsibilities and assign shared permissions.

```mermaid
flowchart TD
    A["IAM Group: Developers"] --> B["Developer A"]
    A --> C["Developer B"]
    A --> D["Developer C"]

    A --> E["Attached IAM Policy"]
    E --> F["Shared Permissions"]

    B --> F
    C --> F
    D --> F
```

An IAM group is not an identity that can sign in to AWS. Individual IAM users authenticate using their own credentials.

# 🗁 Why Use IAM Groups?

Managing permissions individually becomes difficult as the number of users increases.

Consider an organization with 50 developers. If every developer needs the same permissions, attaching and maintaining policies separately for all 50 users creates unnecessary work.

With IAM groups, administrators can:

* Assign permissions to multiple users consistently.
* Simplify onboarding and offboarding.
* Reduce duplicated policy configuration.
* Organize users according to job responsibilities.
* Review permissions at the team level.
* Apply changes to all group members through a shared policy.

# 🗁 IAM Group Architecture

IAM groups participate in permission assignment through group-attached policies.

```mermaid
flowchart TD
    A["AWS Account"] --> B["IAM Groups"]

    B --> C["Developers"]
    B --> D["Administrators"]
    B --> E["Auditors"]

    C --> F["Developer Users"]
    D --> G["Administrator Users"]
    E --> H["Auditor Users"]

    C --> I["Development Policy"]
    D --> J["Administration Policy"]
    E --> K["Read-Only Policy"]

    I --> L["Policy Evaluation"]
    J --> L
    K --> L
```

A user's effective permissions are determined by the applicable policies and authorization controls. Group membership is only one part of that evaluation.

# 🗁 Creating an IAM Group

IAM groups can be created through the AWS Management Console or AWS CLI.

**Using the AWS Management Console**

1. Sign in to the AWS Management Console with an authorized identity.
2. Open the IAM service.
3. Select **User groups**.
4. Choose **Create group**.
5. Enter a group name.
6. Select users to add, if desired.
7. Attach the required permissions policies.
8. Review the configuration.
9. Create the group.

**Using AWS CLI**

Create a group named `Developers`:

```bash
aws iam create-group \
  --group-name Developers
```

Create an administrative group:

```bash
aws iam create-group \
  --group-name Administrators
```

Create a read-only group:

```bash
aws iam create-group \
  --group-name Auditors
```

Verify a group:

```bash
aws iam get-group \
  --group-name Developers
```

List all groups:

```bash
aws iam list-groups
```

# 🗁 Adding Users to a Group

Users can be added to groups according to their job responsibilities.

Add a user to the Developers group:

```bash
aws iam add-user-to-group \
  --user-name developer \
  --group-name Developers
```

Add another user:

```bash
aws iam add-user-to-group \
  --user-name developer2 \
  --group-name Developers
```

Add an auditor:

```bash
aws iam add-user-to-group \
  --user-name auditor \
  --group-name Auditors
```

A user can belong to multiple groups.

For example, a senior developer might belong to both `Developers` and `SecurityReviewers` if the organization requires both sets of permissions.

# 🗁 Listing Group Members

Use the `get-group` command to retrieve group information and its members.

```bash
aws iam get-group \
  --group-name Developers
```

Display only usernames:

```bash
aws iam get-group \
  --group-name Developers \
  --query 'Users[*].UserName' \
  --output table
```

The response includes the group's users and relevant group metadata.

# 🗁 Listing Groups for a User

To determine which groups a user belongs to, use:

```bash
aws iam list-groups-for-user \
  --user-name developer
```

Display only group names:

```bash
aws iam list-groups-for-user \
  --user-name developer \
  --query 'Groups[*].GroupName' \
  --output table
```

This is useful when troubleshooting unexpected permissions or reviewing a user's access.

# 🗁 Attaching Policies to IAM Groups

IAM policies define which AWS actions are allowed or denied.

Policies attached to groups are inherited by the IAM users who belong to those groups.

For example, attach the AWS-managed `ReadOnlyAccess` policy to the Auditors group:

```bash
aws iam attach-group-policy \
  --group-name Auditors \
  --policy-arn arn:aws:iam::aws:policy/ReadOnlyAccess
```

Attach an AWS-managed policy to the Developers group:

```bash
aws iam attach-group-policy \
  --group-name Developers \
  --policy-arn arn:aws:iam::aws:policy/PowerUserAccess
```

`PowerUserAccess` provides broad permissions and is not automatically appropriate for every developer. Select policies according to the actual responsibilities and security requirements.

# 🗁 Listing Group Policies

List managed policies attached to a group:

```bash
aws iam list-attached-group-policies \
  --group-name Developers
```

Display policy names and ARNs:

```bash
aws iam list-attached-group-policies \
  --group-name Developers \
  --query 'AttachedPolicies[*].[PolicyName,PolicyArn]' \
  --output table
```

This helps administrators understand which managed policies contribute permissions to group members.

# 🗁 Detaching Policies from a Group

When a policy is no longer required, detach it from the group.

```bash
aws iam detach-group-policy \
  --group-name Developers \
  --policy-arn arn:aws:iam::aws:policy/PowerUserAccess
```

Detaching a policy from a group affects permissions inherited through that group. It does not remove permissions independently assigned to a user through other policies.

# 🗁 Inline Policies for IAM Groups

IAM groups can also have inline policies.

An inline policy is embedded directly into a specific IAM group rather than being maintained as a separate managed policy.

Create a file named `s3-read-policy.json`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:ListAllMyBuckets"
      ],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "s3:ListBucket"
      ],
      "Resource": "arn:aws:s3:::company-documents"
    },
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

Attach the inline policy:

```bash
aws iam put-group-policy \
  --group-name Developers \
  --policy-name S3ReadAccess \
  --policy-document file://s3-read-policy.json
```

List inline policies:

```bash
aws iam list-group-policies \
  --group-name Developers
```

Retrieve an inline policy:

```bash
aws iam get-group-policy \
  --group-name Developers \
  --policy-name S3ReadAccess
```

Delete an inline policy:

```bash
aws iam delete-group-policy \
  --group-name Developers \
  --policy-name S3ReadAccess
```

Inline policies are suitable for permissions that should remain tightly associated with a particular group. Managed policies are generally more convenient when permissions need to be reused or independently versioned.

# 🗁 Managed Policies Versus Inline Policies

| Feature | Managed policy | Inline policy |
|---|---|---|
| Policy lifecycle | Independent resource | Embedded in an identity |
| Reusability | Can be attached to multiple identities | Associated with one identity |
| Versioning | Supports managed policy versions | No managed-policy version history |
| Administration | Easier to centralize | Managed individually |
| Typical use | Reusable permission sets | Identity-specific permissions |

Both policy types can be used with IAM groups.

# 🗁 Removing Users from a Group

When a user changes responsibilities or no longer requires a group's permissions, remove the user from the group.

```bash
aws iam remove-user-from-group \
  --user-name developer \
  --group-name Developers
```

Verify the user's remaining group memberships:

```bash
aws iam list-groups-for-user \
  --user-name developer
```

Removing a user from a group removes permissions inherited through that group. Other permissions assigned directly to the user or through other groups may remain effective.

# 🗁 Deleting an IAM Group

Before deleting an IAM group, remove its members and detach its policies.

List group members:

```bash
aws iam get-group \
  --group-name Developers
```

Remove each member:

```bash
aws iam remove-user-from-group \
  --user-name developer \
  --group-name Developers
```

List and detach managed policies:

```bash
aws iam list-attached-group-policies \
  --group-name Developers
```

Delete an inline policy:

```bash
aws iam delete-group-policy \
  --group-name Developers \
  --policy-name S3ReadAccess
```

After removing all members and policies, delete the group:

```bash
aws iam delete-group \
  --group-name Developers
```

A group cannot be deleted while it still contains users or has attached policies.

# 🗁 IAM Groups and Permission Evaluation

Group membership contributes to a user's identity-based permissions.

When a user belongs to multiple groups, permissions from applicable identity-based policies are evaluated together.

However, an explicit deny takes precedence over an applicable allow.

Other controls, such as permissions boundaries, service control policies, resource-based policies, and session policies, may also affect the final authorization decision.

```mermaid
flowchart TD
    A["IAM User"] --> B["Group A"]
    A --> C["Group B"]

    B --> D["Policy A"]
    C --> E["Policy B"]

    D --> F["Applicable Permissions"]
    E --> F

    F --> G["Authorization Evaluation"]
    H["Explicit Deny"] --> G
    I["Other Applicable Policy Controls"] --> G

    G --> J["Allow or Deny Request"]
```

Do not assume that membership in a group guarantees access to every resource described by its policies. The complete authorization context must be considered.

# 🗁 Example: Department-Based Access Management

Consider an organization with three departments:

| Group | Responsibilities | Example permissions |
|---|---|---|
| Developers | Application development | Required development-service access |
| Administrators | Infrastructure administration | Approved infrastructure management |
| Auditors | Compliance and review | Read-only access to relevant resources |

A simplified structure:

```mermaid
flowchart TD
    A["AWS Account"] --> B["IAM Groups"]

    B --> C["Developers"]
    B --> D["Administrators"]
    B --> E["Auditors"]

    C --> F["Developer 1"]
    C --> G["Developer 2"]

    D --> H["Admin 1"]

    E --> I["Auditor 1"]
    E --> J["Auditor 2"]
```

When a new developer joins the organization, the administrator can create an IAM user and add it to the Developers group. The user then receives the permissions assigned to that group.

When the developer changes departments, the administrator can remove the user from the old group and add the user to the appropriate new group.

# 🗁 IAM Groups and the Principle of Least Privilege

Groups should represent meaningful permission boundaries based on job responsibilities.

For example:

* Developers should receive only the permissions required to build and deploy applications.
* Auditors should receive read-only permissions for the resources they inspect.
* Administrators should receive elevated permissions only when their responsibilities require them.
* Temporary project teams should not retain unnecessary permissions after their work is complete.

Avoid assigning broad administrative policies to groups simply because they are convenient.

# 🗁 Important IAM Group Limitations

IAM groups have several important characteristics:

* Groups contain IAM users, not other groups.
* Groups cannot authenticate or sign in to AWS.
* A user can belong to multiple groups.
* Group permissions are inherited by group members.
* Groups cannot directly represent federated users or IAM roles.
* Group membership does not replace other authorization controls.
* IAM groups are account-specific and are not a centralized workforce directory.

For large multi-account environments, AWS IAM Identity Center can provide centralized workforce access management.

# 🗁 Troubleshooting Common Problems

| Problem | Possible cause | Resolution |
|---|---|---|
| User does not receive expected permissions | User is not a member of the group | Check group membership |
| Group creation fails | Group name already exists or insufficient permissions | Verify the name and caller permissions |
| Policy attachment fails | Invalid policy ARN or insufficient permissions | Verify the policy and authorization |
| User still has access after removal | Permissions are assigned elsewhere | Review direct and other group policies |
| Group deletion fails | Group still contains users or policies | Remove dependencies first |
| Access is denied despite an allow policy | Explicit deny or another restriction applies | Review the complete policy evaluation context |

# 🗁 Best Practices

* Organize groups around job responsibilities and access requirements.
* Use groups to assign common permissions to multiple users.
* Prefer managed policies for reusable permission sets.
* Apply least-privilege permissions.
* Avoid broad administrative permissions for ordinary users.
* Review group membership regularly.
* Remove users from groups when responsibilities change.
* Monitor IAM changes through AWS CloudTrail.
* Document group ownership and intended permissions.
* Avoid creating excessive groups with overlapping responsibilities.
* Use IAM Identity Center for centralized workforce access across multiple AWS accounts when appropriate.

# 🗁 Practical Exercise

Create a Developers group and assign shared permissions to its members.

**Exercise requirements**

1. Create an IAM group named `Developers`.
2. Add the existing `developer` IAM user to the group.
3. Attach an appropriate managed policy.
4. Verify the group's members.
5. Verify the group's attached policies.
6. Remove the user from the group.
7. Verify that the membership has been removed.

**Verification commands**

Create the group:

```bash
aws iam create-group \
  --group-name Developers
```

Add the user:

```bash
aws iam add-user-to-group \
  --user-name developer \
  --group-name Developers
```

Inspect group members:

```bash
aws iam get-group \
  --group-name Developers \
  --query 'Users[*].UserName' \
  --output table
```

Inspect attached policies:

```bash
aws iam list-attached-group-policies \
  --group-name Developers
```

Remove the user:

```bash
aws iam remove-user-from-group \
  --user-name developer \
  --group-name Developers
```

# 🗁 Knowledge Check

1. What is an AWS IAM group?
2. Can an IAM group sign in to the AWS Management Console?
3. Can an IAM user belong to multiple groups?
4. Can one IAM group contain another IAM group?
5. How do group-attached policies affect IAM users?
6. What is the difference between managed and inline policies?
7. Which AWS CLI command adds a user to a group?
8. What happens to group-inherited permissions when a user is removed?
9. Why should groups be organized around job responsibilities?
10. How do explicit deny policies affect authorization?

# 🗁 Summary

AWS IAM groups simplify permission management by organizing IAM users into collections and assigning shared policies.

They are particularly useful when multiple users perform similar responsibilities and require consistent access.

Key concepts:

* IAM groups contain IAM users.
* A user can belong to multiple groups.
* Group-attached policies provide permissions to members.
* Groups support managed and inline policies.
* Group membership is one component of AWS authorization.
* Least privilege and regular access reviews remain essential.

Use IAM groups to simplify account-level permission administration while considering IAM Identity Center for centralized workforce access across multiple AWS accounts.
