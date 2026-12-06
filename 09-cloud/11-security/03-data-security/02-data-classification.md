# Cloud Data Classification

Cloud data classification is the process of identifying, categorizing, and labeling information according to its sensitivity, confidentiality, business value, and regulatory requirements.

It helps organizations determine how data should be stored, accessed, processed, transmitted, retained, and deleted.

Not all data requires the same level of protection. Public documentation may be shared openly, while customer records, financial information, authentication credentials, and confidential business documents require stronger controls.

Data classification provides a structured foundation for applying appropriate security measures throughout cloud environments.

# 🗁 Learning Objectives

By the end of this document, you should understand:

* What data classification is and why it matters.
* Common data classification levels.
* The difference between data sensitivity and data criticality.
* How to identify and classify cloud data.
* Data classification policies and labeling.
* Automated data discovery and classification.
* Classification-based access control.
* Data classification across AWS, Azure, and Google Cloud.
* Practical implementation and governance.

# 🗁 What Is Data Classification?

Data classification assigns categories to information based on defined organizational criteria.

These categories help determine:

* Who can access the information.
* Where the information can be stored.
* Whether encryption is required.
* How information can be shared.
* Which monitoring controls apply.
* How long information must be retained.
* How information should be deleted.

For example:

| Data | Classification |
|---|---|
| Public product documentation | Public |
| Internal technical procedures | Internal |
| Customer contact information | Confidential |
| Passwords and private encryption keys | Restricted |

Classification must be based on organizational policy and the potential impact of unauthorized disclosure, modification, or loss.

# 🗁 Why Data Classification Matters

**Protect sensitive information**

Identifies information requiring stronger security controls.

**Reduce data exposure**

Helps restrict access to confidential and restricted information.

**Support compliance**

Provides a foundation for implementing applicable regulatory and contractual requirements.

**Improve access management**

Enables permissions to reflect the sensitivity of information.

**Support incident response**

Helps security teams prioritize incidents involving high-impact data.

**Optimize storage and protection costs**

Allows organizations to apply appropriate storage, backup, encryption, and retention controls.

**Improve data governance**

Establishes ownership, handling requirements, and accountability for information assets.

# 🗁 Data Classification Levels

A common classification model contains four levels.

# 🗁 Public Data

Public data is approved for unrestricted distribution.

Examples:

* Public websites.
* Product descriptions.
* Published documentation.
* Public announcements.
* Marketing materials.
* Open-source documentation.

Typical controls:

* Integrity protection.
* Availability controls.
* Basic access management for modification.
* Approval before publication.

Public information does not necessarily mean that it can be modified by everyone.

# 🗁 Internal Data

Internal data is intended for authorized organizational use.

Examples:

* Internal procedures.
* Employee directories.
* Technical architecture documents.
* Internal project reports.
* Operational documentation.
* Non-public business communications.

Typical controls:

* Authenticated access.
* Organization-specific permissions.
* Controlled sharing.
* Standard encryption where appropriate.
* Audit logging for sensitive operations.

Internal information should not be distributed publicly without authorization.

# 🗁 Confidential Data

Confidential data could cause business, financial, legal, or privacy harm if disclosed without authorization.

Examples:

* Customer information.
* Employee records.
* Financial reports.
* Business contracts.
* Private project documents.
* Non-public operational information.

Typical controls:

* Restricted access.
* Strong authentication.
* Encryption at rest and in transit.
* Detailed audit logging.
* Controlled external sharing.
* Defined retention policies.
* Secure backup and recovery.

# 🗁 Restricted Data

Restricted data requires the highest level of protection under an organization's classification policy.

Examples may include:

* Authentication secrets.
* Private cryptographic keys.
* Highly sensitive personal information.
* Critical financial credentials.
* Highly sensitive security investigation records.
* Sensitive production access information.

Typical controls:

* Very limited access.
* Strong identity verification.
* Privileged access management.
* Strong encryption and key protection.
* Detailed monitoring.
* Controlled administrative operations.
* Strict retention and deletion procedures.
* Additional approval for access or transfer.

Classification terminology varies across organizations. Some use labels such as Highly Confidential, Secret, or Top Secret instead of Restricted.

# 🗁 Classification Hierarchy

```mermaid id="1j8v4n"
flowchart TD
    Public[Public]
    Internal[Internal]
    Confidential[Confidential]
    Restricted[Restricted]

    Public --> Internal
    Internal --> Confidential
    Confidential --> Restricted

    PublicNote[Approved for public distribution]
    InternalNote[Organizational use]
    ConfidentialNote[Limited authorized access]
    RestrictedNote[Highly restricted access]

    Public -.-> PublicNote
    Internal -.-> InternalNote
    Confidential -.-> ConfidentialNote
    Restricted -.-> RestrictedNote
```

Moving upward in this hierarchy generally increases the required protection level.

# 🗁 Data Sensitivity vs Data Criticality

Data sensitivity and data criticality are related but different concepts.

**Data sensitivity**

Describes the potential harm caused by unauthorized disclosure or access.

**Data criticality**

Describes the importance of data to business operations and the impact of its loss, corruption, or unavailability.

Example:

| Data | Sensitivity | Criticality |
|---|---|---|
| Public website images | Low | Medium |
| Customer database | High | High |
| Internal development documentation | Medium | Low or Medium |
| Production encryption keys | Very High | Very High |
| Public marketing archive | Low | Low |

A public website may contain low-sensitivity data but still be highly critical to business operations.

Classification policies should consider confidentiality, integrity, and availability requirements rather than relying on a single sensitivity label.

# 🗁 Data Classification Criteria

Organizations can classify information using several criteria.

**Confidentiality impact**

What happens if unauthorized people access the information?

**Integrity impact**

What happens if information is modified or corrupted?

**Availability impact**

What happens if information becomes unavailable?

**Regulatory requirements**

Does the information fall under applicable legal or contractual obligations?

**Business value**

How important is the information to organizational operations?

**Personal information**

Does the information identify or relate to an individual?

**Access requirements**

Which users, departments, applications, and services need access?

**Retention requirements**

How long must the information be preserved?

# 🗁 Data Classification Process

A structured classification process typically follows these stages:

1. Discover data assets.
2. Identify data owners.
3. Understand the data contents.
4. Evaluate sensitivity and business impact.
5. Assign classification labels.
6. Apply handling requirements.
7. Enforce security controls.
8. Monitor access and usage.
9. Review classification periodically.
10. Reclassify or dispose of information when necessary.

```mermaid id="t4q7mf"
flowchart TD
    Discover[Discover Data Assets]
    Owner[Identify Data Owner]
    Inspect[Inspect Data Contents]
    Assess[Assess Sensitivity and Impact]
    Classify[Assign Classification]
    Label[Apply Data Labels]
    Protect[Apply Security Controls]
    Monitor[Monitor and Audit]
    Review[Periodic Review]

    Discover --> Owner
    Owner --> Inspect
    Inspect --> Assess
    Assess --> Classify
    Classify --> Label
    Label --> Protect
    Protect --> Monitor
    Monitor --> Review
    Review -->|Reassess| Assess
```

# 🗁 Data Discovery

Data discovery identifies where information is stored and processed.

Cloud data may exist in:

* Object storage buckets.
* Managed databases.
* File storage.
* Virtual machine disks.
* Data warehouses.
* Data lakes.
* Application logs.
* Backup repositories.
* SaaS platforms.
* Development and testing environments.

An accurate data inventory should record:

| Field | Description |
|---|---|
| Data asset | Name of the dataset or resource |
| Owner | Responsible business or technical owner |
| Location | Cloud account, project, region, or storage resource |
| Data type | Customer, financial, operational, or other |
| Classification | Assigned sensitivity level |
| Access | Authorized identities and services |
| Encryption | Encryption status and key arrangement |
| Retention | Required retention period |
| Backup | Backup and recovery configuration |
| Review date | Last classification review |

# 🗁 Data Ownership

Every important data asset should have an accountable owner.

A data owner is responsible for decisions about:

* Data classification.
* Business purpose.
* Access requirements.
* Sharing permissions.
* Retention.
* Reclassification.
* Disposal requirements.

A data custodian or platform administrator may implement the technical controls, while the data owner remains accountable for the business handling requirements.

Example responsibility model:

| Role | Responsibility |
|---|---|
| Data owner | Defines classification and access requirements |
| Data steward | Maintains data definitions and quality |
| Data custodian | Implements technical protection controls |
| Security team | Defines security standards and monitors compliance |
| Compliance team | Reviews regulatory and policy requirements |
| Data user | Handles information according to policy |

# 🗁 Data Labeling

Data labeling attaches classification metadata to information.

Labels may be applied to:

* Files.
* Documents.
* Emails.
* Database records.
* Storage objects.
* Data catalog entries.
* Cloud resources.

Example labels:

```text
classification: confidential
data_owner: finance
business_unit: accounting
retention: 7-years
encryption_required: true
external_sharing: restricted
```

Labels may be implemented through metadata, document sensitivity labels, database tags, or data catalog classifications.

A label alone does not protect information. Enforcement mechanisms must use the label to apply appropriate controls.

# 🗁 Metadata-Based Classification

Metadata describes information about a data asset.

Example:

```json
{
  "asset_name": "customer-records",
  "classification": "confidential",
  "owner": "customer-operations",
  "data_type": "personal-information",
  "encryption": "required",
  "access_level": "restricted",
  "retention": "according-to-policy"
}
```

Metadata can support:

* Automated discovery.
* Access policy decisions.
* Compliance reporting.
* Data lineage.
* Retention management.
* Security monitoring.

Metadata itself may contain sensitive information and should be protected where appropriate.

# 🗁 Automated Data Classification

Manual classification can become difficult when organizations manage large amounts of cloud data.

Automated classification tools help identify sensitive information by inspecting data patterns, content, and metadata.

Common detection techniques include:

**Pattern matching**

Identifies known formats such as email addresses, phone numbers, and identification numbers.

**Regular expressions**

Matches data according to defined text patterns.

**Keyword detection**

Finds terms associated with sensitive information.

**Machine learning**

Uses trained models to identify possible sensitive content and contextual relationships.

**Metadata analysis**

Uses resource metadata, labels, and schemas to infer classification.

Automated results should be reviewed according to risk. Detection systems can produce false positives and false negatives.

# 🗁 Example Classification Rules

Example rules:

| Detection | Suggested Classification |
|---|---|
| Public product documentation | Public |
| Internal architecture diagrams | Internal |
| Customer email addresses | Confidential |
| Financial account information | Confidential or Restricted |
| API secret keys | Restricted |
| Private cryptographic keys | Restricted |

These are illustrative mappings. Final classification must follow organizational policy and applicable legal requirements.

# 🗁 Data Classification and Access Control

Classification should influence access decisions.

For example:

```mermaid id="6mvyq3"
flowchart TD
    Request[Access Request]
    Identity[Verify Identity]
    Resource[Identify Data Classification]
    Policy[Evaluate Access Policy]

    Public[Public Access Rules]
    Internal[Internal Access Rules]
    Confidential[Confidential Access Rules]
    Restricted[Restricted Access Rules]

    Allow[Grant Authorized Access]
    Deny[Deny Access]
    Audit[Record Access Event]

    Request --> Identity
    Identity --> Resource
    Resource --> Policy

    Policy --> Public
    Policy --> Internal
    Policy --> Confidential
    Policy --> Restricted

    Public --> Allow
    Internal --> Allow
    Confidential --> Allow
    Restricted --> Allow

    Policy --> Deny
    Allow --> Audit
    Deny --> Audit
```

Access decisions should consider the identity, requested operation, resource, context, and applicable policy.

# 🗁 Classification-Based Security Controls

| Control | Public | Internal | Confidential | Restricted |
|---|---|---|---|---|
| Authentication | Standard | Required | Strong | Strong with additional verification |
| Access scope | Approved public access | Organization | Limited authorized identities | Very limited identities |
| Encryption at rest | Based on policy | Based on policy | Required by policy | Required by policy |
| Encryption in transit | HTTPS where applicable | Secure transport | Required | Required |
| Audit logging | Publication and administrative events | Relevant access events | Detailed access events | Enhanced audit controls |
| External sharing | Approved publication | Restricted | Explicit approval | Highly restricted |
| Retention | Defined policy | Defined policy | Controlled retention | Strict retention and disposal |
| Backup protection | Standard | Standard | Enhanced | Strong isolation and deletion protection |

The exact requirements should be documented in a classification and handling policy.

# 🗁 Data Classification in AWS

AWS offers services and capabilities that can support data discovery and classification.

**Amazon Macie**

Helps discover and identify sensitive data in Amazon S3 using managed data identifiers, custom data identifiers, and other supported discovery capabilities.

**AWS Glue Data Catalog**

Provides metadata management for data assets.

**AWS Lake Formation**

Supports centralized permissions and data access governance for supported data lake resources.

**AWS IAM**

Controls identity and resource access.

**Amazon S3 Object Tags**

Can attach metadata labels to objects and support policy-based workflows.

Example object tags:

```bash
aws s3api put-object-tagging \
  --bucket <bucket-name> \
  --key customer-data.csv \
  --tagging 'TagSet=[
    {Key=classification,Value=confidential},
    {Key=owner,Value=customer-operations}
  ]'
```

Retrieve object tags:

```bash
aws s3api get-object-tagging \
  --bucket <bucket-name> \
  --key customer-data.csv
```

Inspect Macie accounts:

```bash
aws macie2 get-macie-session \
  --region <aws-region>
```

Macie availability and supported features depend on region and account configuration.

# 🗁 Data Classification in Azure

Microsoft Azure provides services for data discovery, governance, and classification.

**Microsoft Purview**

Supports data governance, cataloging, data discovery, and classification capabilities across supported data sources.

**Microsoft Purview Information Protection**

Supports sensitivity labels and information protection workflows.

**Azure Storage Metadata**

Can store metadata associated with supported storage resources and objects.

**Azure RBAC**

Controls access to Azure resources.

**Microsoft Defender for Cloud**

Helps identify security risks and misconfigurations in supported cloud resources.

Example: Add metadata to a blob.

```bash
az storage blob metadata update \
  --account-name <storage-account-name> \
  --container-name <container-name> \
  --name customer-data.csv \
  --metadata classification=confidential owner=customer-operations \
  --auth-mode login
```

Inspect blob properties:

```bash
az storage blob show \
  --account-name <storage-account-name> \
  --container-name <container-name> \
  --name customer-data.csv \
  --auth-mode login
```

Metadata labels should be connected to appropriate access and governance policies.

# 🗁 Data Classification in Google Cloud

Google Cloud provides services and metadata capabilities for classifying and protecting information.

**Sensitive Data Protection**

Supports data discovery, inspection, and de-identification capabilities.

**Dataplex Universal Catalog**

Supports metadata management, discovery, and data governance capabilities.

**Cloud Storage Metadata**

Allows metadata to be associated with storage objects.

**Cloud IAM**

Controls access to Google Cloud resources.

**BigQuery Policy Tags**

Support column-level access control for supported BigQuery data governance workflows.

Example: Inspect a storage object.

```bash
gcloud storage objects describe \
  gs://<bucket-name>/customer-data.csv
```

Set custom metadata:

```bash
gcloud storage objects update \
  gs://<bucket-name>/customer-data.csv \
  --update-custom-metadata=classification=confidential,owner=customer-operations
```

Metadata should be combined with IAM policies and other enforcement controls.

# 🗁 Data Classification in Databases

Databases can contain information with different sensitivity levels.

Classification may be applied at several levels:

* Database.
* Schema.
* Table.
* Column.
* Row.
* Individual data field.

Example:

| Database Object | Data | Classification |
|---|---|---|
| users.email | Customer email address | Confidential |
| users.password_hash | Authentication verifier | Restricted |
| products.name | Public product name | Public |
| payments.card_token | Payment token | Confidential |
| audit_logs.event | Security audit record | Internal or Confidential |

Column-level classification is particularly useful when a single table contains both public and sensitive attributes.

# 🗁 Example PostgreSQL Data Dictionary

A data dictionary can document classification metadata.

```sql
CREATE TABLE data_classification_registry (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    schema_name TEXT NOT NULL,
    table_name TEXT NOT NULL,
    column_name TEXT,
    classification TEXT NOT NULL,
    data_owner TEXT NOT NULL,
    description TEXT,
    review_date DATE,
    CONSTRAINT valid_classification CHECK (
        classification IN (
            'public',
            'internal',
            'confidential',
            'restricted'
        )
    )
);
```

Example records:

```sql
INSERT INTO data_classification_registry (
    schema_name,
    table_name,
    column_name,
    classification,
    data_owner,
    description,
    review_date
)
VALUES
(
    'public',
    'users',
    'email',
    'confidential',
    'customer-operations',
    'Customer email address',
    CURRENT_DATE
),
(
    'public',
    'users',
    'password_hash',
    'restricted',
    'identity-team',
    'Password verification data',
    CURRENT_DATE
);
```

Query classification metadata:

```sql
SELECT
    schema_name,
    table_name,
    column_name,
    classification,
    data_owner
FROM data_classification_registry
ORDER BY classification, table_name;
```

This registry is an illustrative governance structure. It does not automatically enforce database permissions or encryption.

# 🗁 Data Classification in Data Lakes

Data lakes may store large volumes of structured, semi-structured, and unstructured information.

Examples include:

* CSV files.
* JSON documents.
* Parquet datasets.
* Application logs.
* Images.
* Audio files.
* Video files.
* Machine learning datasets.

Classification challenges include:

* Large data volumes.
* Unknown file contents.
* Duplicate datasets.
* Missing metadata.
* Mixed sensitivity within a dataset.
* Data copied between environments.

Recommended practices:

* Maintain a central data catalog.
* Use automated discovery.
* Apply classification metadata.
* Track data lineage.
* Restrict access by dataset and column where supported.
* Monitor data movement.
* Define retention and deletion policies.

# 🗁 Data Lineage

Data lineage describes where data originates, how it changes, and where it is consumed.

Example:

```mermaid id="7ty8j2"
flowchart LR
    Source[Customer Database]
    Extract[Data Extraction]
    Transform[Data Transformation]
    Lake[Cloud Data Lake]
    Warehouse[Data Warehouse]
    Reports[Analytics Reports]

    Source --> Extract
    Extract --> Transform
    Transform --> Lake
    Lake --> Warehouse
    Warehouse --> Reports
```

Data lineage helps organizations understand:

* Data origin.
* Processing history.
* Data transformations.
* Downstream dependencies.
* Potential exposure points.
* The impact of classification changes.

# 🗁 Data Classification and Compliance

Data classification supports compliance by identifying information that requires special handling.

Depending on the organization's activities and jurisdictions, relevant requirements may include:

* GDPR.
* PCI DSS.
* HIPAA.
* ISO/IEC 27001.
* Local privacy and data protection legislation.
* Contractual security requirements.

Classification does not itself establish compliance. Organizations must implement and demonstrate the required controls, processes, and governance measures.

# 🗁 Classification Governance

A classification program should define:

**Classification policy**

Defines classification levels, criteria, and handling requirements.

**Data ownership**

Assigns accountable owners to data assets.

**Labeling standards**

Defines how classification labels and metadata are applied.

**Access policy**

Connects classification to authorization requirements.

**Review schedule**

Defines when classification decisions must be reviewed.

**Exception management**

Documents approved deviations from standard handling requirements.

**Audit requirements**

Defines how classification accuracy and policy enforcement are evaluated.

# 🗁 Common Data Classification Mistakes

**Classifying only structured data**

Sensitive information may also exist in documents, images, logs, backups, and unstructured files.

**Using too many classification levels**

An overly complex model can make classification inconsistent and difficult to maintain.

**Using labels without enforcement**

A classification label does not automatically prevent unauthorized access.

**Ignoring data copies**

Exports, replicas, snapshots, and backups may contain the same sensitive information as the original dataset.

**Failing to assign ownership**

Unowned data assets are more likely to become unmanaged.

**Over-classifying everything**

If all information is classified as highly sensitive, meaningful distinctions become difficult to enforce.

**Under-classifying sensitive records**

Misclassified information may receive insufficient protection.

**Never reviewing labels**

Business purpose, data contents, and regulatory requirements can change.

**Ignoring automated classification errors**

Automated detection requires validation and exception handling.

# 🗁 Troubleshooting Classification Problems

| Problem | Possible Cause | Investigation |
|---|---|---|
| Sensitive data is unlabeled | Discovery or classification gap | Inspect data inventory and scanning coverage |
| Incorrect classification | Poor classification rules | Review policy criteria and detection results |
| Access is too broad | Label not connected to authorization | Inspect IAM and resource policies |
| Metadata is missing | Incomplete labeling workflow | Review ingestion and data pipeline configuration |
| Sensitive data appears in backups | Backup classification not inherited | Review backup inventory and protection policies |
| Classification differs between environments | Inconsistent governance | Compare labels and policy versions |
| Automated scanner produces false positives | Detection pattern is too broad | Tune identifiers and validate findings |

# 🗁 Practical Lab: Create a Data Classification Policy

**Objective**

Define a classification model for a sample cloud application.

**Scenario**

A cloud application stores:

* Product information.
* Employee records.
* Customer contact information.
* Payment transaction references.
* Application logs.
* API credentials.

**Tasks**

1. Define four classification levels.
2. Identify the data owner for each dataset.
3. Assign a classification level.
4. Define allowed access.
5. Define encryption requirements.
6. Define external sharing rules.
7. Define retention requirements.
8. Document monitoring requirements.
9. Review exceptions.
10. Produce a classification matrix.

**Expected Result**

Every dataset should have an owner, classification, and documented handling requirements.

# 🗁 Practical Lab: Add Classification Metadata to Cloud Storage

**Objective**

Attach classification metadata to cloud storage objects.

**Tasks**

1. Create a test storage bucket.
2. Upload a sample file.
3. Add a classification label.
4. Add a data owner label.
5. Inspect the metadata.
6. Create an access policy that reflects the intended classification.
7. Test authorized and unauthorized access.
8. Document the results.

Example metadata:

```json
{
  "classification": "confidential",
  "data_owner": "finance",
  "data_type": "financial-records",
  "external_sharing": "restricted"
}
```

**Expected Result**

The storage object should have traceable classification metadata, and access should be governed by enforceable permissions.

# 🗁 Practical Lab: Build a PostgreSQL Classification Registry

**Objective**

Create a small data classification registry for a PostgreSQL database.

**Tasks**

1. Create the `data_classification_registry` table.
2. Register sensitive columns.
3. Assign owners.
4. Record classification levels.
5. Query all restricted information.
6. Identify records requiring review.
7. Document how database permissions will enforce the classifications.

Example query:

```sql
SELECT
    schema_name,
    table_name,
    column_name,
    data_owner
FROM data_classification_registry
WHERE classification = 'restricted';
```

**Expected Result**

The database should contain a searchable classification inventory for registered data assets.

# 🗁 Data Classification Checklist

* [ ] Classification policy is documented.
* [ ] Classification levels are defined.
* [ ] Data assets are inventoried.
* [ ] Data owners are assigned.
* [ ] Sensitive data is identified.
* [ ] Classification labels are applied.
* [ ] Handling requirements are documented.
* [ ] Access controls reflect classification.
* [ ] Encryption requirements are defined.
* [ ] Data sharing rules are established.
* [ ] Backups and replicas are included.
* [ ] Retention requirements are documented.
* [ ] Automated discovery is reviewed.
* [ ] Classification exceptions are documented.
* [ ] Classification accuracy is periodically audited.

# 🗁 Best Practices

* Use a simple, consistently defined classification model.
* Assign an accountable owner to each important data asset.
* Classify data according to confidentiality, integrity, and availability impact.
* Include structured and unstructured information.
* Apply labels during data ingestion where possible.
* Use automated discovery to support large environments.
* Validate automated classification results.
* Connect classification labels to enforceable security controls.
* Protect data copies, snapshots, replicas, and backups.
* Maintain data lineage and ownership information.
* Review classification when business or regulatory requirements change.
* Integrate classification into application and DevOps workflows.
* Keep policies and handling requirements documented.

# 🗁 Knowledge Check

**What is data classification?**

The process of categorizing information according to sensitivity, business impact, and protection requirements.

**What are four common classification levels?**

Public, Internal, Confidential, and Restricted.

**What is the difference between data sensitivity and data criticality?**

Sensitivity measures the impact of unauthorized disclosure, while criticality measures the importance of information to business operations.

**Why is data ownership important?**

It establishes accountability for classification, access, sharing, retention, and disposal decisions.

**What is data labeling?**

Attaching classification metadata or labels to data assets.

**Does a classification label automatically enforce access control?**

No. It must be connected to policies and technical enforcement mechanisms.

**What is automated data classification?**

Using patterns, metadata, machine learning, or content inspection to identify and categorize information.

**Why should backups also be classified?**

Backups may contain the same sensitive information as production datasets and require appropriate protection.

**What is data lineage?**

The record of where data originates, how it is transformed, and where it is used.

**Does classification alone guarantee regulatory compliance?**

No. It supports compliance but must be combined with the required technical, organizational, and governance controls.

# 🗁 Summary

Cloud data classification provides a structured way to identify information according to its sensitivity and business importance.

The major classification levels are:

* Public.
* Internal.
* Confidential.
* Restricted.

An effective classification program includes:

* Data discovery.
* Data ownership.
* Classification criteria.
* Metadata and labeling.
* Automated discovery.
* Access control integration.
* Retention and disposal requirements.
* Monitoring and periodic review.

Classification is the foundation for applying appropriate protection controls across cloud storage, databases, applications, backups, and data pipelines.

The central principle is to understand what information an organization holds before deciding how that information should be protected.
