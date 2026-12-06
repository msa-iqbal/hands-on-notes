# Identity and Access Management

Identity and Access Management (IAM) is the discipline of managing digital identities and controlling their access to cloud resources, applications, services, and data.

Every cloud interaction involves an identity. A person accessing a cloud console, an application connecting to a database, or an automated pipeline deploying infrastructure must authenticate and receive appropriate permissions.

IAM ensures that the right identity can access the right resource, perform the right operation, under the right conditions.

A well-designed cloud IAM system provides:

* Identity lifecycle management.
* Authentication.
* Authorization.
* User and group management.
* Role-based access control.
* Permission policies.
* Service and workload identities.
* Federated identity.
* Single sign-on.
* Privileged access management.
* Access auditing.
* Least-privilege enforcement.

IAM is a foundational part of cloud security because compromised or excessively privileged identities can expose infrastructure and sensitive information.

# 🗁 Learning Objectives

By the end of this section, you should understand:

* IAM architecture and terminology.
* Authentication and authorization.
* Users, groups, and roles.
* Identity policies and permission evaluation.
* Service accounts and workload identities.
* Role-based access control.
* Least-privilege access.
* Federated identity.
* Single sign-on.
* IAM implementation across AWS, Azure, and Google Cloud.
* Identity security monitoring and auditing.
* Practical IAM architecture and troubleshooting.

# 🗁 What Is Identity and Access Management?

IAM is a collection of technologies, policies, and processes used to identify entities and control their access to resources.

An identity represents an entity that can interact with a system.

Common identity types include:

| Identity Type | Description | Example |
|---|---|---|
| Human identity | Represents a person | Cloud administrator |
| Application identity | Represents an application | Backend API |
| Service identity | Represents an automated service | Backup service |
| Device identity | Represents a managed device | Corporate laptop |
| External identity | Represents an identity from another organization | Federated partner user |
| Workload identity | Represents a running workload | Kubernetes application |

IAM manages both authentication and authorization.

# 🗁 IAM Architecture

A typical IAM system contains identities, authentication mechanisms, authorization policies, protected resources, and audit systems.

```mermaid
flowchart TD
    Principal[User or Workload Identity]
    AuthN[Authentication]
    Context[Context and Conditions]
    Policy[Authorization Policy]
    Decision{Access Decision}
    Resource[Cloud Resource]
    Audit[Audit and Monitoring]

    Principal --> AuthN
    AuthN --> Context
    Context --> Policy
    Policy --> Decision
    Decision -->|Allow| Resource
    Decision -->|Deny| Resource
    AuthN --> Audit
    Policy --> Audit
    Decision --> Audit
```

The authorization decision determines whether an authenticated identity can perform a requested action on a particular resource.

# 🗁 Core IAM Components

| Component | Purpose |
|---|---|
| Identity | Represents a person, application, or workload |
| Authentication | Verifies an identity |
| Authorization | Determines permitted actions |
| User | Represents a human or managed account |
| Group | Organizes identities |
| Role | Defines a set of permissions or an assignable access profile |
| Policy | Specifies access rules |
| Permission | Defines an allowed or denied operation |
| Resource | The object being accessed |
| Session | A temporary authenticated interaction |
| Identity Provider | Authenticates identities and issues identity assertions or tokens |
| Audit Log | Records identity and access activity |

# 🗁 Authentication and Authorization

Authentication and authorization are related but separate security processes.

**Authentication answers:**

Who are you?

Examples:

* Password verification.
* Multi-factor authentication.
* Security keys.
* Certificate-based authentication.
* Federated login.

**Authorization answers:**

What are you allowed to do?

Examples:

* Read a storage object.
* Create a virtual machine.
* Modify a database.
* Deploy an application.
* Manage IAM policies.

```mermaid
flowchart TD
    User[Identity]
    Login[Authentication]
    Verified{Identity Verified?}
    Access[Authorization]
    Allowed{Permission Granted?}
    Resource[Requested Resource]
    Denied[Access Denied]

    User --> Login
    Login --> Verified
    Verified -->|No| Denied
    Verified -->|Yes| Access
    Access --> Allowed
    Allowed -->|Yes| Resource
    Allowed -->|No| Denied
```

Successful authentication does not automatically grant access to every resource.

# 🗁 IAM Across Cloud Providers

Each major cloud provider implements IAM using its own terminology and architecture.

| Concept | AWS | Microsoft Azure | Google Cloud |
|---|---|---|---|
| Main IAM system | AWS IAM | Microsoft Entra ID and Azure RBAC | Cloud IAM |
| Human identity | IAM user or federated identity | Entra ID user | Cloud Identity or federated identity |
| Group | IAM group | Entra ID group | Google group |
| Permission assignment | IAM policy | Azure role assignment | IAM policy binding |
| Workload identity | IAM role | Managed identity | Service account |
| Role-based access | IAM roles and policies | Azure RBAC | IAM roles |
| Audit | CloudTrail | Azure Activity Log and Entra audit logs | Cloud Audit Logs |

The terminology differs, but the underlying objective is consistent: authenticate identities and authorize only the operations they require.

# 🗁 IAM Security Principles

# 🗁 Least Privilege

Grant only the permissions necessary for a task.

For example, an application that reads objects from a storage bucket should not receive permission to delete buckets, change account policies, or administer unrelated resources.

# 🗁 Deny by Default

Access should be denied unless an applicable authorization rule grants it.

Explicit deny rules, where supported, can override otherwise applicable permissions.

# 🗁 Separation of Duties

Separate sensitive responsibilities to reduce the risk of misuse.

Examples:

* Developers deploy applications but cannot modify security policies.
* Security administrators manage security controls but do not approve their own exceptions.
* Auditors inspect configurations without changing them.

# 🗁 Strong Authentication

Use appropriate authentication assurance for the sensitivity of an operation.

Recommended mechanisms include:

* Multi-factor authentication.
* Phishing-resistant authentication.
* Short-lived credentials.
* Conditional access.
* Device-based access controls.
* Certificate-based authentication where appropriate.

# 🗁 Centralized Identity Management

Use a consistent identity management approach across cloud environments.

Centralization can improve:

* Account lifecycle management.
* Authentication policies.
* Access reviews.
* Security monitoring.
* Employee onboarding and offboarding.
* Cross-cloud access governance.

# 🗁 IAM Access Lifecycle

Identity access should follow a controlled lifecycle.

```mermaid
flowchart TD
    Request[Identity or Access Request]
    Approval[Approval and Verification]
    Provision[Provision Identity]
    Assign[Assign Roles and Permissions]
    Use[Authenticate and Access Resources]
    Review[Periodic Access Review]
    Decision{Access Still Required?}
    Retain[Retain or Adjust Access]
    Revoke[Revoke Access]
    Archive[Record and Archive Evidence]

    Request --> Approval
    Approval --> Provision
    Provision --> Assign
    Assign --> Use
    Use --> Review
    Review --> Decision
    Decision -->|Yes| Retain
    Retain --> Use
    Decision -->|No| Revoke
    Revoke --> Archive
```

Important lifecycle activities include:

* Identity creation.
* Identity verification.
* Access approval.
* Role assignment.
* Authentication.
* Permission review.
* Credential renewal.
* Access modification.
* Identity suspension.
* Access revocation.
* Audit record retention.

# 🗁 Identity and Access Architecture

A cloud organization should define how identities access different environments and resources.

Example architecture:

```mermaid
flowchart TD
    Employee[Employee]
    IdP[Central Identity Provider]
    MFA[MFA and Authentication Policies]
    Federation[Federation or SSO]
    Cloud[Cloud Environment]

    subgraph Environments
        Dev[Development]
        Test[Testing]
        Prod[Production]
    end

    Employee --> IdP
    IdP --> MFA
    MFA --> Federation
    Federation --> Cloud
    Cloud --> Dev
    Cloud --> Test
    Cloud --> Prod
```

Production access should have stronger controls where justified by risk, such as additional approvals, restricted administrative roles, and just-in-time access.

# 🗁 Identity Governance

Identity governance defines how access is requested, approved, assigned, reviewed, and removed.

Important governance processes include:

* Identity ownership.
* Role design.
* Access request workflows.
* Approval requirements.
* Periodic access certification.
* Privileged access reviews.
* Separation of duties.
* External identity management.
* Emergency access procedures.
* Audit evidence retention.

Organizations should define clear owners for identities, roles, policies, and sensitive resources.

# 🗁 Cloud IAM Security Monitoring

IAM activity should be monitored continuously.

Important events include:

* Failed authentication attempts.
* Unusual login locations.
* Privileged role assignments.
* Permission policy changes.
* Access key creation.
* Credential rotation.
* MFA configuration changes.
* Disabled identities.
* Suspicious service account activity.
* Unexpected federation changes.

Use cloud audit logs and security monitoring services to investigate unusual identity activity.

# 🗁 Common IAM Risks

| Risk | Description | Mitigation |
|---|---|---|
| Excessive permissions | Identity has unnecessary access | Apply least privilege |
| Credential theft | Passwords or tokens are compromised | MFA and credential protection |
| Unused identities | Accounts remain active unnecessarily | Identity lifecycle automation |
| Long-lived credentials | Credentials remain valid for extended periods | Short-lived credentials |
| Public trust relationships | Unrestricted external identities can assume roles | Restrict federation trust |
| Policy misconfiguration | Access rules grant unintended permissions | Policy validation and review |
| Shared accounts | Individual activity cannot be attributed reliably | Individual identities |
| Privileged account compromise | Administrative access is misused | Strong authentication and privileged access controls |

# 🗁 Practical IAM Design Example

Consider a cloud-hosted web application with these components:

* Developers.
* Cloud administrators.
* Security analysts.
* A backend API.
* A database.
* A deployment pipeline.
* A monitoring service.

A possible access design:

| Identity | Required Access | Restricted Access |
|---|---|---|
| Developer | Development application resources | Production administration |
| Cloud Administrator | Approved infrastructure administration | Untracked emergency access |
| Security Analyst | Security logs and findings | Application data modification |
| Backend API | Required database operations | Cloud account administration |
| Deployment Pipeline | Approved deployment operations | Unrelated account resources |
| Monitoring Service | Metrics and logs | Unnecessary write access |
| Auditor | Read-only compliance evidence | Resource modification |

This design separates human and workload access and limits permissions according to responsibilities.

# 🗁 IAM Implementation Roadmap

A practical implementation sequence:

1. Inventory human and workload identities.
2. Identify sensitive cloud resources.
3. Define identity ownership.
4. Establish authentication requirements.
5. Configure MFA and federation.
6. Design groups and roles.
7. Create permission policies.
8. Separate production and non-production access.
9. Implement workload identities.
10. Enable identity audit logging.
11. Establish access review procedures.
12. Automate provisioning and deprovisioning.
13. Test authorization boundaries.
14. Monitor and improve IAM controls.

# 🗁 Hands-On Learning Path

This section follows the verified curriculum structure:

| Order | Directory | Document | Main Focus |
|---|---|---|---|
| 1 | `01-iam-fundamentals/` | `01-iam-basics.md` | IAM concepts and architecture |
| 2 | `01-iam-fundamentals/` | `02-authentication.md` | Identity verification |
| 3 | `01-iam-fundamentals/` | `03-authorization.md` | Permission decisions |
| 4 | `02-users-and-groups/` | `01-users.md` | User identity management |
| 5 | `02-users-and-groups/` | `02-groups.md` | Group-based access |
| 6 | `03-roles/` | `01-roles.md` | Role design and assignment |
| 7 | `04-policies/` | `01-policies.md` | IAM policy structure |
| 8 | `04-policies/` | `02-policy-evaluation.md` | Permission evaluation |
| 9 | `05-service-accounts/` | `01-service-accounts.md` | Workload identities |
| 10 | `06-rbac/` | `01-rbac.md` | Role-based access control |
| 11 | `07-least-privilege/` | `01-least-privilege.md` | Permission minimization |
| 12 | `08-federated-identity/` | `01-federation.md` | Cross-domain identity |
| 13 | `08-federated-identity/` | `02-single-sign-on.md` | Single sign-on |

# 🗁 Recommended Practical Tools

| Tool | Purpose |
|---|---|
| AWS IAM | AWS identity and permission management |
| AWS IAM Identity Center | Workforce access to AWS accounts and applications |
| Microsoft Entra ID | Identity and authentication management |
| Azure RBAC | Azure resource authorization |
| Google Cloud IAM | Google Cloud resource permissions |
| Google Cloud Identity | Workforce identity management |
| OpenID Connect | Federated authentication |
| OAuth 2.0 | Delegated authorization |
| SAML 2.0 | Enterprise identity federation |
| Terraform | IAM infrastructure automation |
| Open Policy Agent | Policy evaluation and enforcement |

# 🗁 IAM Checklist

* [ ] All identities have defined owners.
* [ ] Human and workload identities are separated.
* [ ] MFA is enabled for privileged identities.
* [ ] Authentication policies are documented.
* [ ] Role assignments follow least privilege.
* [ ] Unused identities are disabled or removed.
* [ ] Shared accounts are avoided.
* [ ] Workload credentials are managed securely.
* [ ] Federation trust relationships are restricted.
* [ ] Privileged access is monitored.
* [ ] Access reviews are scheduled.
* [ ] Identity changes are audited.
* [ ] Deprovisioning is controlled.
* [ ] Emergency access is documented and tested.

# 🗁 Knowledge Check

1. What is Identity and Access Management?
2. What is the difference between an identity and a resource?
3. How do authentication and authorization differ?
4. What is the purpose of an IAM policy?
5. Why is least privilege important?
6. What does deny by default mean?
7. Why should human and workload identities be separated?
8. What is separation of duties?
9. What is identity federation?
10. Why should access be reviewed periodically?
11. What is the purpose of an audit log?
12. What risks are associated with long-lived credentials?
13. How does centralized identity management help cloud governance?
14. What is the purpose of workload identity?
15. How can an organization detect suspicious IAM activity?

# 🗁 Summary

Identity and Access Management provides the foundation for controlling access to cloud resources.

It combines identity lifecycle management, authentication, authorization, users, groups, roles, policies, service identities, federation, and access governance.

A secure IAM architecture applies least privilege, strong authentication, separation of duties, centralized governance, and continuous monitoring.

The following documents explore these components individually, beginning with IAM fundamentals and progressing toward advanced identity management across cloud platforms.
