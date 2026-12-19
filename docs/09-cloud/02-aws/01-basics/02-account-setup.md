# AWS Account Setup

An AWS account is the primary boundary for accessing and managing Amazon Web Services resources. It provides an isolated environment for deploying infrastructure, managing identities, configuring security, monitoring usage, and controlling costs.

Proper account setup is an essential first step in AWS administration. A secure configuration helps prevent unauthorized access, unexpected charges, and accidental exposure of cloud resources.

# 🗁 Learning Objectives

By the end of this document, you should understand:

* What an AWS account is and how it works.
* How to create and configure an AWS account.
* The difference between the root user and IAM users.
* How to secure an account with multi-factor authentication.
* How to configure billing alerts and budgets.
* How to establish basic account security practices.
* How to verify that an account is ready for development.

# 🗁 What Is an AWS Account?

An AWS account is a container for AWS resources, identities, permissions, billing information, and service configurations.

Every AWS account has:

* A unique 12-digit account ID.
* A root user associated with the account's registration email address.
* Independent billing and service usage records.
* Access to AWS services and regional infrastructure.
* Identity and access management through AWS IAM.
* Security and configuration boundaries.

An AWS account can contain resources such as:

* EC2 instances.
* S3 buckets.
* RDS databases.
* Lambda functions.
* VPC networks.
* IAM users, groups, and roles.

# 🗁 AWS Account Architecture

An AWS account provides a logical boundary for resources and access management.

```mermaid
flowchart TD
    A["AWS Account"] --> B["Identity and Access"]
    A --> C["Compute Resources"]
    A --> D["Storage Resources"]
    A --> E["Networking"]
    A --> F["Databases"]
    A --> G["Monitoring"]
    A --> H["Billing"]

    B --> B1["Root User"]
    B --> B2["IAM Users"]
    B --> B3["IAM Roles"]

    C --> C1["EC2"]
    C --> C2["Lambda"]

    D --> D1["S3"]
    D --> D2["EBS"]

    E --> E1["VPC"]
    E --> E2["Subnets"]

    F --> F1["RDS"]
    F --> F2["DynamoDB"]
```

# 🗁 Prerequisites for Creating an Account

Before creating an AWS account, prepare:

| Requirement | Purpose |
|---|---|
| Email address | Account registration and communication |
| Strong password | Root user authentication |
| Phone number | Identity verification |
| Payment method | Billing and account verification |
| Contact information | Account ownership and support |
| MFA device | Additional authentication security |

Use an email address that you control and can retain for the long term.

For production environments, use an organization-controlled email address rather than an employee's personal email address.

# 🗁 Creating an AWS Account

AWS provides an account registration process through its official website.

**Account registration:** <https://aws.amazon.com/>

Follow these steps:

1. Open the AWS website.
2. Select **Create an AWS Account**.
3. Enter your email address.
4. Provide an account name.
5. Verify your email address using the verification code.
6. Create a strong root user password.
7. Enter the required contact information.
8. Select an appropriate account type.
9. Provide the requested payment information.
10. Complete identity verification.
11. Select an appropriate support plan.
12. Complete the registration process.

After registration, sign in to the AWS Management Console.

<caption>Account registration interface</caption>

# 🗁 AWS Account Types

During registration, AWS generally distinguishes between two account types.

**Personal account**

Designed for individual users who want to learn AWS, experiment with services, or operate personal workloads.

**Business account**

Designed for organizations and businesses that need to manage cloud infrastructure for commercial or organizational purposes.

Choose the account type that accurately reflects the intended ownership and usage.

# 🗁 Understanding the Root User

The root user is the original identity created when an AWS account is registered.

It has unrestricted access to the account and can perform actions that ordinary IAM identities cannot.

Root user characteristics:

* Uses the email address associated with account registration.
* Has full account-level privileges.
* Can manage account settings.
* Can change account ownership information.
* Can close the AWS account.
* Can perform certain tasks that require root credentials.

The root user should not be used for routine administration or application access.

**Recommended practice:** Secure the root user and use IAM identities or federated access for everyday operations.

# 🗁 Root User vs IAM User

| Feature | Root User | IAM User |
|---|---|---|
| Creation | Created during registration | Created by an authorized administrator |
| Identity | Account registration email | IAM username |
| Permissions | Full account access | Explicitly assigned permissions |
| Account management | Can perform root-only operations | Limited by assigned permissions |
| Routine usage | Avoid | Use only when needed |
| MFA | Strongly recommended | Strongly recommended |
| Deletion | Cannot be independently deleted while retaining the account | Can be deleted |

Modern AWS environments commonly prefer IAM roles and federation over long-lived IAM user credentials.

# 🗁 Secure the Root User

Root user security is one of the most important parts of initial account configuration.

Recommended steps:

1. Use a long, unique password.
2. Enable multi-factor authentication.
3. Store recovery information securely.
4. Avoid sharing root credentials.
5. Do not create root access keys for routine programmatic access.
6. Use root credentials only for tasks that specifically require them.
7. Review root account activity periodically.

# 🗁 Enable Multi-Factor Authentication

Multi-factor authentication (MFA) adds another authentication factor beyond a password.

Even if someone obtains the password, they cannot normally sign in without the additional authentication factor.

AWS supports several MFA options, including:

* Authenticator applications.
* Hardware security keys.
* Other supported MFA devices.

For strong protection, use a phishing-resistant hardware security key where supported.

**Configuration steps:**

1. Sign in as the root user.
2. Open the AWS account security credentials page.
3. Locate the MFA section.
4. Choose the option to assign an MFA device.
5. Follow the enrollment instructions.
6. Verify the device.
7. Confirm that MFA is enabled.

The root user should have MFA enabled before routine account operations begin.

# 🗁 Understanding the AWS Account ID

Every AWS account has a unique 12-digit account ID.

Example:

```text
123456789012
```

The account ID is used in several AWS operations, including:

* Identifying the account.
* Constructing IAM resource ARNs.
* Configuring cross-account permissions.
* Referencing account-owned resources.
* Configuring certain service integrations.

An account ID is not a password or secret credential, but it should still be handled appropriately in public configurations.

# 🗁 Find Your AWS Account ID

You can find your account ID in the AWS Management Console.

**Method 1: Console navigation**

1. Sign in to the AWS Management Console.
2. Open the account menu in the upper-right corner.
3. Locate the account ID.

**Method 2: AWS CLI**

After configuring an authenticated AWS CLI identity, run:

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

The command returns information about the identity associated with the active credentials.

# 🗁 Configure Account-Level Security

After registration, review the account's security configuration.

Important security tasks include:

| Security Area | Recommended Configuration |
|---|---|
| Root user | Strong password and MFA |
| IAM | Least-privilege permissions |
| Credentials | Avoid unnecessary long-lived access keys |
| CloudTrail | Enable account activity auditing |
| Security contacts | Configure security notification contacts |
| Regions | Review which AWS Regions are enabled |
| Access | Use roles and federation where appropriate |
| Monitoring | Configure security and operational alerts |

Account security is an ongoing responsibility rather than a one-time setup activity.

# 🗁 Configure Billing Information

AWS uses the account's billing configuration to calculate and collect charges for service consumption.

Billing-related tasks include:

* Reviewing payment methods.
* Configuring billing contacts.
* Monitoring monthly costs.
* Reviewing service-level usage.
* Configuring budgets.
* Investigating unexpected charges.

Open the AWS Billing and Cost Management console to review account billing settings.

<https://console.aws.amazon.com/billing/>

# 🗁 Configure AWS Budgets

AWS Budgets helps monitor spending against predefined financial thresholds.

You can create budgets based on:

* Total monthly cost.
* Service-specific cost.
* Usage.
* Reservation utilization.
* Savings Plans utilization.

For a learning account, create a small monthly cost budget and configure notifications.

Example budget configuration:

| Setting | Example |
|---|---|
| Budget name | Learning-Environment-Budget |
| Budget type | Cost budget |
| Period | Monthly |
| Budget amount | $10 |
| Notification threshold | 50% |
| Notification threshold | 80% |
| Notification threshold | 100% |
| Notification recipient | Your email address |

The amount above is an illustrative configuration, not a recommendation for every workload.

A budget notification is an alert, not a hard spending limit. Resources can continue generating charges after a threshold is reached.

# 🗁 AWS Free Tier and Free Offers

AWS provides free usage offers for eligible services and accounts.

The availability and structure of free offers can vary depending on the account creation date, service, Region, and current AWS terms.

Understand the following before launching resources:

* Some offers are limited by usage quantity.
* Some offers are limited by duration.
* Usage beyond an included allowance may be charged.
* Certain resources generate charges even when not actively processing requests.
* Data transfer and storage can introduce additional costs.

Always review the current AWS Free Tier and pricing information before creating resources.

Official information:

<https://aws.amazon.com/free/>

# 🗁 Verify Your Account Configuration

After completing initial setup, verify the account's readiness.

A basic verification checklist:

* [ ] AWS account registration completed.
* [ ] Root user password configured.
* [ ] Root user MFA enabled.
* [ ] Account ID identified.
* [ ] Billing information reviewed.
* [ ] Billing contacts configured.
* [ ] Budget created.
* [ ] Budget notifications configured.
* [ ] IAM access strategy planned.
* [ ] Security contacts reviewed.

# 🗁 Account Setup Workflow

The following diagram summarizes the initial account setup process.

```mermaid
flowchart TD
    A["Start"] --> B["Create AWS Account"]
    B --> C["Verify Email"]
    C --> D["Complete Registration"]
    D --> E["Sign In as Root User"]
    E --> F["Enable Root MFA"]
    F --> G["Review Account Security"]
    G --> H["Configure Billing"]
    H --> I["Create AWS Budget"]
    I --> J["Plan IAM Access"]
    J --> K["Verify Configuration"]
    K --> L["Account Ready for Development"]
```

# 🗁 Common Account Setup Mistakes

**Using the root user for daily activities**

Root credentials have unrestricted account access. Use appropriately scoped identities for routine tasks.

**Not enabling MFA**

A password alone provides weaker protection than multi-factor authentication.

**Creating unnecessary access keys**

Long-lived access keys increase credential exposure risk. Prefer temporary credentials through IAM roles and federation.

**Ignoring billing notifications**

Unexpected usage can create charges. Configure budgets and review billing information regularly.

**Sharing credentials**

Credentials should belong to individual identities. Avoid shared administrator accounts.

**Deploying resources without understanding pricing**

Different services have different pricing models. Review service pricing before deploying infrastructure.

**Ignoring account ownership**

An AWS account should have a clearly defined owner and controlled access to its registration email address and recovery mechanisms.

# 🗁 Practical Exercises

**Exercise: Create and Secure an AWS Account**

1. Register an AWS account.
2. Sign in as the root user.
3. Enable root MFA.
4. Locate the account ID.
5. Review the account security settings.
6. Review the billing console.
7. Create a monthly cost budget.
8. Configure budget notification emails.
9. Document the account's security configuration.

**Exercise: Understand Account Identity**

After configuring an authorized AWS CLI identity, execute:

```bash
aws sts get-caller-identity
```

Identify the following fields:

* `UserId`
* `Account`
* `Arn`

Explain how these values identify the current AWS principal and account.

**Exercise: Design an Account Security Policy**

Write a short policy describing:

* Who owns the AWS account.
* Who can access administrative functions.
* How MFA is enforced.
* How credentials are managed.
* How billing alerts are handled.
* How account activity is reviewed.

# 🗁 Best Practices

* Protect the root user with a strong password and MFA.
* Avoid using root credentials for everyday operations.
* Use IAM roles and federation for human and workload access where possible.
* Apply least-privilege permissions.
* Avoid unnecessary long-lived access keys.
* Configure billing budgets and notifications.
* Maintain accurate account and security contacts.
* Review account activity and security configurations regularly.
* Keep account ownership and recovery information under organizational control.
* Use AWS Organizations when multiple accounts need centralized governance.

# 🗁 Key Takeaways

* An AWS account is the primary boundary for AWS resources, access, and billing.
* The root user has unrestricted account-level privileges.
* IAM identities and roles provide controlled access to AWS resources.
* MFA adds an additional authentication factor.
* Account IDs uniquely identify AWS accounts.
* Budgets help monitor spending but do not automatically stop charges.
* Secure account configuration should happen before deploying workloads.

# 🗁 Further Learning

* [AWS Account Management](https://docs.aws.amazon.com/accounts/latest/reference/accounts-welcome.html)
* [AWS Identity and Access Management](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html)
* [AWS Multi-Factor Authentication](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_mfa.html)
* [AWS Billing and Cost Management](https://docs.aws.amazon.com/cost-management/latest/userguide/what-is-costmanagement.html)
* [AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)
* [AWS Free Tier](https://aws.amazon.com/free/)
