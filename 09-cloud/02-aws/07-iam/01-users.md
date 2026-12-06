# AWS IAM Users

AWS Identity and Access Management (IAM) users represent identities within an AWS account. An IAM user can represent a person, application, automation process, or legacy workload that requires access to AWS resources.

Each IAM user has its own identity and can be assigned permissions through:

* Directly attached IAM policies.
* IAM groups.
* Permissions boundaries.
* Other applicable policy controls.

IAM users are account-specific. They are not the same as users in an external identity provider or users in AWS IAM Identity Center.

# 🗁 What Is an IAM User?

An IAM user is an identity that can authenticate to AWS and receive permissions to perform authorized actions.

For example, an organization might create IAM users for:

* A developer who needs access to development resources.
* An administrator responsible for account configuration.
* An auditor who needs read-only access.
* A legacy application that uses long-term credentials.

An IAM user can have two main types of credentials:

* **Console credentials:** A username and password used to sign in to the AWS Management Console.
* **Programmatic credentials:** Access keys consisting of an access key ID and secret access key, used by AWS CLI, SDKs, and API requests.

These credentials are independent. An IAM user can have console access, programmatic access, both, or neither.

# 🗁 IAM User Architecture

An IAM user is an identity, not an AWS resource itself. Permissions determine which AWS resources and operations the identity can access.

```mermaid
flowchart TD
    A["IAM User"] --> B["Authentication"]
    B --> C["AWS Management Console"]
    B --> D["AWS CLI / SDK / API"]

    A --> E["Permission Assignment"]
    E --> F["Direct IAM Policies"]
    E --> G["IAM Groups"]
    E --> H["Permissions Boundary"]

    F --> I["Policy Evaluation"]
    G --> I
    H --> I

    I --> J["Authorized AWS Actions"]
    I --> K["Access Denied"]
```

# 🗁 IAM User Versus AWS Account Root User

The AWS account root user is the identity created when an AWS account is established. It has extensive account-level privileges and should be protected carefully.

An IAM user is a separate identity created inside the account.

| Feature | Root user | IAM user |
|---|---|---|
| Creation | Created with the AWS account | Created by an authorized identity |
| Permissions | Full account-level access, subject to applicable AWS controls | Determined by assigned permissions |
| Number | One root user per account | Multiple IAM users |
| Daily administration | Avoid routine use | Can be used where appropriate |
| MFA | Strongly recommended | Strongly recommended |
| Access keys | Avoid creating them | Can have programmatic access keys |

The root user should be reserved for tasks that specifically require root credentials. Routine administration should use appropriately authorized identities.

# 🗁 Creating an IAM User

IAM users can be created through the AWS Management Console or AWS CLI.

**Using the AWS Management Console**

1. Sign in to the AWS Management Console using an authorized identity.
2. Open the IAM service.
3. Navigate to **Users**.
4. Select **Create user**.
5. Enter a username.
6. Configure the required access options.
7. Add the user to an appropriate group, if applicable.
8. Review the configuration.
9. Create the user.

<text color="secondary">Console labels and available options may change as AWS updates its interface.</text>

**Using AWS CLI**

Create a user:

```bash
aws iam create-user \
  --user-name developer
```

Verify the user:

```bash
aws iam get-user \
  --user-name developer
```

List IAM users:

```bash
aws iam list-users
```

The commands operate against the AWS account selected by the active CLI credentials and configuration.

# 🗁 Creating a User with a Path

IAM users can be organized using paths. Paths are useful for distinguishing identities belonging to different departments, teams, or application areas.

For example:

```bash
aws iam create-user \
  --user-name developer \
  --path /engineering/
```

Another example:

```bash
aws iam create-user \
  --user-name auditor \
  --path /security/auditors/
```

A path is an organizational identifier. It does not automatically grant or restrict permissions.

# 🗁 Configuring Console Access

An IAM user can be configured with a console password.

Console access is useful when a person needs to interact with AWS services through the browser.

When creating or managing console credentials, consider:

* Use a strong, unique password.
* Require MFA.
* Avoid sharing user accounts.
* Follow the organization's password and authentication requirements.
* Disable console access when it is no longer needed.

The AWS CLI command below creates a login profile for an existing IAM user:

```bash
aws iam create-login-profile \
  --user-name developer \
  --password 'ReplaceWithAUniquePassword' \
  --password-reset-required
```

The `--password-reset-required` option requires the user to change the password at the next console sign-in.

To inspect the login profile:

```bash
aws iam get-login-profile \
  --user-name developer
```

If the user has no console login profile, this command returns an error.

# 🗁 Configuring Programmatic Access

Programmatic access allows an IAM user to authenticate through AWS access keys.

An access key consists of:

* **Access key ID:** Identifies the access key.
* **Secret access key:** A confidential value used to authenticate requests.

Create an access key:

```bash
aws iam create-access-key \
  --user-name developer
```

The response contains the access key ID and secret access key.

The secret access key is displayed only when the key is created. Store it securely and never commit it to source control.

List access keys:

```bash
aws iam list-access-keys \
  --user-name developer
```

Inspect access-key metadata:

```bash
aws iam list-access-keys \
  --user-name developer \
  --query 'AccessKeyMetadata[*].[AccessKeyId,Status,CreateDate]' \
  --output table
```

Deactivate an access key:

```bash
aws iam update-access-key \
  --user-name developer \
  --access-key-id AKIAEXAMPLE \
  --status Inactive
```

Delete an access key:

```bash
aws iam delete-access-key \
  --user-name developer \
  --access-key-id AKIAEXAMPLE
```

For workloads running on AWS compute services, prefer IAM roles and temporary credentials over long-term IAM user access keys.

# 🗁 IAM User Permissions

Creating an IAM user does not automatically grant access to AWS services.

Permissions must be provided through IAM policies or other applicable authorization mechanisms.

For example, a user with an S3 read-only policy might be able to list and retrieve objects but not upload or delete them.

```mermaid
flowchart TD
    A["IAM User: developer"] --> B["IAM Group: Developers"]
    B --> C["IAM Policy: S3 Read Access"]
    C --> D["Amazon S3"]
    D --> E["List Objects"]
    D --> F["Get Objects"]
    D --> G["Put Objects: Denied"]
```

Policies can be attached directly to users, but assigning permissions through groups is generally easier to manage for teams of people.

# 🗁 Attaching a Managed Policy to a User

A managed policy can be attached directly to an IAM user.

For example, attach the AWS-managed `ReadOnlyAccess` policy:

```bash
aws iam attach-user-policy \
  --user-name developer \
  --policy-arn arn:aws:iam::aws:policy/ReadOnlyAccess
```

List policies attached directly to a user:

```bash
aws iam list-attached-user-policies \
  --user-name developer
```

Detach the policy:

```bash
aws iam detach-user-policy \
  --user-name developer \
  --policy-arn arn:aws:iam::aws:policy/ReadOnlyAccess
```

`ReadOnlyAccess` is a broad AWS-managed policy. For production environments, consider narrower permissions that match the user's actual responsibilities.

# 🗁 Creating and Managing MFA

Multi-factor authentication adds another verification factor to the authentication process.

An IAM user can be configured with MFA using supported virtual or hardware MFA devices.

MFA helps protect accounts even when passwords are compromised.

The typical enrollment process is:

1. Select the IAM user in the IAM console.
2. Open the security credentials section.
3. Assign an MFA device.
4. Follow the enrollment process.
5. Verify the device using the required authentication codes.

IAM also supports MFA device management through CLI operations.

List MFA devices:

```bash
aws iam list-mfa-devices \
  --user-name developer
```

The MFA device must be configured and associated with the correct identity before it can be used for authentication.

# 🗁 IAM User Security Credentials

IAM users can have several credential types and security settings.

| Credential or setting | Purpose |
|---|---|
| Console password | Browser-based authentication |
| Access key | Programmatic authentication |
| MFA device | Additional authentication factor |
| Signing certificate | Legacy certificate-based authentication |
| SSH public key | Legacy CodeCommit SSH authentication |
| Service-specific credentials | Credentials for supported AWS services |

Not every IAM user needs every credential type.

For example, a human developer who uses IAM Identity Center does not necessarily need a permanent IAM user or long-term access keys.

# 🗁 Credential Rotation and Lifecycle Management

Credentials should be managed throughout their lifecycle.

A typical lifecycle includes:

```mermaid
flowchart TD
    A["Create Identity"] --> B["Configure Authentication"]
    B --> C["Assign Permissions"]
    C --> D["Monitor Usage"]
    D --> E{"Still Required?"}
    E -->|Yes| F["Review Credentials and Access"]
    F --> D
    E -->|No| G["Disable Credentials"]
    G --> H["Remove Identity"]
```

Important lifecycle operations include:

* Creating users only when required.
* Reviewing active credentials.
* Rotating credentials according to organizational policy.
* Deactivating unused access keys.
* Removing unnecessary permissions.
* Disabling credentials before deleting identities when appropriate.
* Maintaining an auditable record of identity changes.

# 🗁 Reviewing IAM User Activity

IAM user activity can be reviewed through AWS monitoring and auditing services.

Useful sources include:

* **AWS CloudTrail:** Records supported AWS API activity, including IAM management events.
* **IAM Credential Report:** Provides account-level information about IAM users and credential status.
* **IAM Access Analyzer:** Helps identify external access and supports policy analysis.
* **AWS CloudWatch:** Can receive and monitor relevant logs and metrics when configured.

Generate an IAM credential report:

```bash
aws iam generate-credential-report
```

Retrieve the report:

```bash
aws iam get-credential-report
```

The report is returned as encoded content. Decode it before reviewing the CSV data.

The credential report helps identify conditions such as:

* Users without MFA.
* Unused access keys.
* Old credentials.
* Users without console passwords.
* Inactive or missing credential types.

# 🗁 Deleting an IAM User

An IAM user should be removed when the identity is no longer required.

Before deleting a user, review its dependencies and remove associated credentials and resources.

Typical cleanup operations include:

1. Remove the user from IAM groups.
2. Detach managed policies.
3. Delete inline policies.
4. Deactivate and delete access keys.
5. Delete the console login profile.
6. Remove MFA devices.
7. Remove other associated credentials.
8. Delete the IAM user.

Example commands:

Remove the user from a group:

```bash
aws iam remove-user-from-group \
  --user-name developer \
  --group-name Developers
```

List access keys:

```bash
aws iam list-access-keys \
  --user-name developer
```

Delete an access key:

```bash
aws iam delete-access-key \
  --user-name developer \
  --access-key-id AKIAEXAMPLE
```

Delete the login profile:

```bash
aws iam delete-login-profile \
  --user-name developer
```

Delete the user:

```bash
aws iam delete-user \
  --user-name developer
```

The final deletion succeeds only after dependent IAM resources and credentials have been handled.

# 🗁 IAM Users and IAM Identity Center

AWS IAM users and AWS IAM Identity Center users serve different identity-management approaches.

| Feature | IAM users | IAM Identity Center |
|---|---|---|
| Identity scope | Individual AWS account | Centralized access management |
| Primary purpose | Account-level identities | Workforce access to AWS accounts and applications |
| Authentication | IAM credentials | Identity Center authentication and configured identity sources |
| Permission assignment | IAM policies and groups | Permission sets and account assignments |
| Temporary access | Available through supported mechanisms | Commonly uses temporary role credentials |
| Workforce management | More manual across accounts | Centralized |

For organizations managing employees across multiple AWS accounts, IAM Identity Center is generally the preferred workforce access solution.

IAM users remain relevant for specific account-level use cases and legacy integrations, but should not be created unnecessarily.

# 🗁 Common IAM User Problems

| Problem | Possible cause | Resolution |
|---|---|---|
| Console sign-in fails | Incorrect password or missing login profile | Verify console credentials |
| Access denied | Missing or restricted permissions | Review applicable policies |
| CLI authentication fails | Invalid or inactive access key | Verify credentials and key status |
| MFA authentication fails | Incorrect device or code | Verify device configuration and time synchronization |
| User cannot access S3 | Missing S3 permissions | Review identity and resource policies |
| User deletion fails | Remaining credentials or attached resources | Remove dependencies first |
| Access works in one account but not another | IAM users are account-specific | Verify the active AWS account |

# 🗁 Best Practices

* Prefer IAM Identity Center for workforce access across multiple AWS accounts.
* Avoid using the root user for routine administration.
* Enable MFA for human identities.
* Give users only the permissions required for their responsibilities.
* Prefer IAM groups for managing permissions across teams.
* Avoid long-term access keys whenever temporary credentials are available.
* Never share IAM user credentials between people.
* Never store secret access keys in source code or public repositories.
* Monitor credential usage and remove unused credentials.
* Review IAM users and permissions regularly.
* Use separate identities for separate responsibilities.
* Document identity ownership and access requirements.

# 🗁 Practical Exercise

Create a developer IAM user and configure a basic access-management workflow.

**Exercise requirements**

1. Create an IAM user named `developer`.
2. Create an IAM group named `Developers`.
3. Add the user to the group.
4. Attach an appropriate managed policy to the group.
5. Enable MFA for the user.
6. Inspect the user's permissions.
7. Generate an IAM credential report.
8. Remove the user after completing the exercise.

**Verification commands**

```bash
aws iam get-user \
  --user-name developer
```

```bash
aws iam list-groups-for-user \
  --user-name developer
```

```bash
aws iam list-attached-user-policies \
  --user-name developer
```

```bash
aws iam list-mfa-devices \
  --user-name developer
```

# 🗁 Knowledge Check

1. What is an AWS IAM user?
2. What is the difference between an IAM user and the AWS account root user?
3. What are the two primary credential types used by IAM users?
4. Does creating an IAM user automatically grant AWS permissions?
5. Why are IAM groups useful?
6. What information is included in an AWS access key?
7. Why should long-term access keys be avoided when temporary credentials are available?
8. What is the purpose of MFA?
9. Which AWS service records supported IAM API activity?
10. What is the difference between IAM users and IAM Identity Center users?

# 🗁 Summary

AWS IAM users provide account-level identities that can authenticate to AWS and receive permissions through IAM policies and other authorization mechanisms.

They support console and programmatic access, but each credential type must be managed carefully.

For secure identity management:

* Use individual identities.
* Apply least-privilege permissions.
* Enable MFA.
* Prefer temporary credentials for workloads.
* Monitor authentication and API activity.
* Remove unnecessary identities and credentials.

For modern workforce access across multiple AWS accounts, consider AWS IAM Identity Center rather than creating large numbers of permanent IAM users.
