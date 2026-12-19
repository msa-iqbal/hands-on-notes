# Amazon Machine Images (AMI)

An **Amazon Machine Image (AMI)** is a preconfigured template used to launch Amazon EC2 instances. It provides the information required to create an instance, including the operating system, software, configuration, and storage settings.

AMIs make it possible to create multiple EC2 instances with a consistent software environment without manually installing and configuring everything each time.

# 🗁 What Is an AMI?

An AMI is a packaged image containing the information needed to launch an EC2 instance.

Depending on how it is created, an AMI can include:

* An operating system, such as Amazon Linux, Ubuntu, or Windows Server.
* Preinstalled applications and runtime environments.
* Application configuration files.
* Required system libraries and dependencies.
* Storage configuration and block device mappings.
* Launch permissions and other image metadata.

For example, a development team can create an AMI containing:

* Ubuntu Server.
* Node.js.
* Nginx.
* Application dependencies.
* Monitoring agents.
* Security configurations.

Every EC2 instance launched from that AMI starts with the same prepared environment.

# 🗁 How AMIs Work

An AMI acts as a blueprint for creating EC2 instances.

The general workflow is:

1. Select an existing AMI or create a custom one.
2. Choose an EC2 instance type.
3. Configure networking, security groups, and storage.
4. Launch the EC2 instance.
5. EC2 provisions the instance using the selected AMI.

```mermaid
flowchart TD
    A["Select an AMI"] --> B["Choose Instance Type"]
    B --> C["Configure Storage"]
    C --> D["Configure Networking and Security"]
    D --> E["Launch EC2 Instance"]
    E --> F["Instance Initialization"]
    F --> G["Running EC2 Instance"]
```

An AMI does not represent a running virtual machine. It is a reusable image from which EC2 instances can be launched.

# 🗁 AMI Components

An AMI contains several important components.

**Root volume template**

Defines the root storage volume used by the instance. It contains the operating system and may contain installed software and configuration.

**Block device mappings**

Specify the storage devices to attach to an instance when it launches, including the root volume and additional EBS volumes.

**Launch permissions**

Control which AWS accounts can use an AMI. An AMI can be private, shared with specific accounts, or publicly available.

**Metadata**

Contains information such as the image architecture, virtualization type, boot mode, and other launch-related properties.

# 🗁 AMI Types

AMIs can be classified according to their source and intended use.

**Amazon-provided AMIs**

Images provided and maintained by AWS.

Examples include:

* Amazon Linux.
* Amazon Linux 2023.
* Windows Server images.
* Other AWS-provided operating system images.

**AWS Marketplace AMIs**

Images published by third-party vendors through AWS Marketplace.

They may include:

* Commercial operating systems.
* Security appliances.
* Database platforms.
* Development environments.
* Enterprise applications.

Some Marketplace images require additional software subscriptions or licensing fees.

**Community AMIs**

Images shared publicly by AWS customers and other publishers.

They can provide useful preconfigured environments, but their publisher, contents, maintenance status, and security should be evaluated before use.

**Custom AMIs**

Images created by an organization or individual to meet specific requirements.

They are commonly used for standardized application environments, deployment automation, and infrastructure consistency.

# 🗁 EBS-Backed and Instance Store-Backed AMIs

EC2 AMIs can use different root device storage types.

**EBS-backed AMIs**

An EBS-backed AMI uses an Amazon Elastic Block Store volume as the root device.

Characteristics:

* The root volume is persistent independently of the instance's running state.
* The instance can generally be stopped and restarted.
* The root EBS volume can be configured and resized according to supported EBS options.
* Snapshots can be used to back up and reproduce the root volume.
* The root volume may incur storage charges even when the instance is stopped.

**Instance store-backed AMIs**

An instance store-backed AMI uses instance store storage for its root device.

Characteristics:

* The root storage is tied to the physical host.
* The instance cannot be stopped and restarted in the same way as an EBS-backed instance.
* Instance store data is temporary and can be lost when the instance is terminated or the underlying host fails.
* The instance generally supports reboot and termination operations, subject to its configuration.

| Feature | EBS-backed | Instance store-backed |
|---|---|---|
| Root storage | EBS volume | Instance store |
| Persistence | Independent of instance lifecycle, subject to volume settings | Temporary |
| Stop and restart | Supported | Not supported |
| Root volume snapshots | Supported | Not supported as an EBS root volume |
| Storage lifecycle | Managed separately from instance | Tied to instance and host |
| Typical use | General-purpose workloads | Specialized temporary-storage workloads |

EBS-backed AMIs are the common choice for modern EC2 deployments.

# 🗁 Public, Private, and Shared AMIs

AMI visibility determines which AWS accounts can use an image.

**Private AMIs**

Private AMIs are available only to their owner by default.

They are appropriate for internal applications, company environments, and custom deployment templates.

**Public AMIs**

Public AMIs can be used by AWS customers when launching instances.

They are commonly provided by AWS, software vendors, and community publishers.

**Shared AMIs**

An AMI owner can grant launch permissions to specific AWS accounts.

This allows organizations to distribute standardized images across multiple AWS accounts without making them publicly available.

# 🗁 Finding an AMI

You can find AMIs through the AWS Management Console or AWS CLI.

In the EC2 console:

1. Open the AWS Management Console.
2. Navigate to EC2.
3. Select **AMIs** under the Images section.
4. Choose the image ownership filter.
5. Search for an operating system or image name.
6. Review the image details.
7. Select the AMI when launching an instance.

Important information to verify includes:

* AMI ID.
* Operating system.
* Architecture.
* Virtualization type.
* Root device type.
* Creation date.
* Image owner.
* Supported boot mode.

AMI IDs are specific to an AWS Region. An AMI available in one Region is not automatically available in another.

# 🗁 Creating a Custom AMI

A custom AMI can be created from an existing EC2 instance.

A typical workflow is:

1. Launch an EC2 instance from a trusted base AMI.
2. Install the required software.
3. Configure the operating system.
4. Apply security updates.
5. Configure application dependencies.
6. Remove temporary files and sensitive information.
7. Stop or prepare the instance according to the image creation workflow.
8. Create an AMI from the instance.
9. Wait for the image and associated snapshots to become available.
10. Launch a new instance using the custom AMI.

For example, a company can prepare an EC2 instance with its standard web server environment and create an AMI from it. Other environments can then launch identical instances without repeating the installation process.

# 🗁 Creating an AMI Using the AWS Management Console

To create an AMI from an existing instance:

1. Open the EC2 console.
2. Select **Instances**.
3. Select the instance you want to use.
4. Open the **Actions** menu.
5. Select **Image and templates**.
6. Choose **Create image**.
7. Enter an image name.
8. Provide an optional description.
9. Review the storage configuration.
10. Select **Create image**.

AWS creates the AMI and associated snapshots.

The image may initially appear with a pending status. Wait until its state becomes available before using it to launch instances.

# 🗁 Creating an AMI Using AWS CLI

The AWS CLI provides commands for managing AMIs.

**List available AMIs owned by your account:**

```bash
aws ec2 describe-images \
  --owners self \
  --region us-east-1
```

**Find Amazon Linux images:**

```bash
aws ec2 describe-images \
  --owners amazon \
  --filters \
    "Name=name,Values=al2023-ami-*" \
    "Name=state,Values=available" \
  --query "Images[*].[ImageId,Name,CreationDate]" \
  --output table \
  --region us-east-1
```

**Create an AMI from an EC2 instance:**

```bash
aws ec2 create-image \
  --instance-id i-0123456789abcdef0 \
  --name "web-server-ami" \
  --description "Standard web server image" \
  --no-reboot \
  --region us-east-1
```

The `--no-reboot` option tells AWS not to reboot the instance before creating the image. This can reduce downtime, but it may result in an image that is not fully consistent if applications are writing data during image creation.

For production workloads, consider application-aware backup procedures and an appropriate consistency strategy.

**Check AMI status:**

```bash
aws ec2 describe-images \
  --owners self \
  --filters "Name=name,Values=web-server-ami" \
  --query "Images[*].[ImageId,State]" \
  --output table \
  --region us-east-1
```

# 🗁 Launching an EC2 Instance From a Custom AMI

After an AMI becomes available, you can use it to launch additional EC2 instances.

Example:

```bash
aws ec2 run-instances \
  --image-id ami-0123456789abcdef0 \
  --instance-type t3.micro \
  --key-name my-key-pair \
  --security-group-ids sg-0123456789abcdef0 \
  --subnet-id subnet-0123456789abcdef0 \
  --count 1 \
  --region us-east-1
```

Important parameters:

* `--image-id`: AMI used to create the instance.
* `--instance-type`: Hardware configuration.
* `--key-name`: EC2 key pair for supported SSH access.
* `--security-group-ids`: Security groups associated with the instance.
* `--subnet-id`: Subnet in which the instance is launched.
* `--count`: Number of instances to launch.

The new instance inherits the operating system and software environment contained in the AMI. Instance-specific configuration, such as networking and security groups, is supplied during launch.

# 🗁 Copying AMIs Across Regions

AMIs are Regional resources. To use an AMI in another AWS Region, you must copy it.

For example, an organization may maintain its primary infrastructure in `us-east-1` and deploy the same application in `ap-southeast-1`.

The process is:

1. Identify the source AMI.
2. Select the destination Region.
3. Copy the AMI.
4. Wait for the copied image to become available.
5. Launch instances from the destination AMI.

AWS CLI example:

```bash
aws ec2 copy-image \
  --source-region us-east-1 \
  --source-image-id ami-0123456789abcdef0 \
  --name "web-server-ami-copy" \
  --region ap-southeast-1
```

The copied AMI receives a different AMI ID in the destination Region.

AMI copying is useful for:

* Multi-Region deployments.
* Disaster recovery.
* Regional application environments.
* Standardized infrastructure provisioning.

# 🗁 Sharing AMIs Between AWS Accounts

Organizations often use multiple AWS accounts for development, testing, staging, and production.

A custom AMI can be shared with another account through launch permissions.

**Grant launch permission:**

```bash
aws ec2 modify-image-attribute \
  --image-id ami-0123456789abcdef0 \
  --launch-permission \
  "Add=[{UserId=123456789012}]" \
  --region us-east-1
```

Replace the example account ID with the destination AWS account ID.

**Remove launch permission:**

```bash
aws ec2 modify-image-attribute \
  --image-id ami-0123456789abcdef0 \
  --launch-permission \
  "Remove=[{UserId=123456789012}]" \
  --region us-east-1
```

Sharing an AMI does not automatically share every associated encrypted EBS snapshot permission. If the AMI uses encrypted snapshots, the destination account also needs the appropriate permissions to use the encryption key and snapshots.

# 🗁 AMI Lifecycle Management

AMIs should be managed throughout their lifecycle to maintain reliable and secure infrastructure.

A typical lifecycle includes:

```mermaid
flowchart TD
    A["Select Base AMI"] --> B["Launch EC2 Instance"]
    B --> C["Install and Configure Software"]
    C --> D["Apply Security Updates"]
    D --> E["Create Custom AMI"]
    E --> F["Test AMI"]
    F --> G["Publish or Share AMI"]
    G --> H["Deploy EC2 Instances"]
    H --> I["Create Updated Image"]
    I --> J["Retire Old AMI"]
```

**Versioning**

Use meaningful names and descriptions to identify AMI versions.

For example:

```text
web-server-ami-v1
web-server-ami-v2
web-server-ami-v3
```

A more descriptive naming convention can include the operating system, application, environment, and build date:

```text
ubuntu-web-production-2026-11-30
```

**Deprecation**

An AMI can be marked as deprecated to indicate that it should no longer be selected for new deployments.

Deprecation does not immediately delete the image.

**Deregistration**

Deregistering an AMI removes its registration from EC2 and prevents it from being used for new launches through that AMI registration.

Deregistering an AMI does not necessarily delete its associated EBS snapshots. Review and remove snapshots separately when they are no longer required.

**Retention**

Maintain a defined retention policy for older images. Keep the versions required for rollback, auditing, and disaster recovery while removing unnecessary resources.

# 🗁 AMI Security Best Practices

Custom AMIs can contain operating system configurations, application files, credentials, and other sensitive information.

Follow these practices:

* Use trusted base images.
* Apply operating system and software security updates.
* Remove temporary files and unnecessary packages.
* Never bake passwords, private keys, access tokens, or long-lived credentials into an image.
* Use IAM roles to provide applications with AWS permissions.
* Restrict AMI launch permissions.
* Review public AMIs carefully before using them.
* Protect encrypted EBS snapshots and their KMS keys.
* Scan images for known vulnerabilities.
* Keep AMIs updated when security patches become available.
* Use consistent image-building and testing procedures.
* Retire outdated images that are no longer supported.

A custom AMI should contain reusable software and configuration, not environment-specific secrets.

# 🗁 AMI and EC2 Launch Templates

AMIs and EC2 launch templates serve different purposes.

An AMI defines the machine image used to create an instance.

An EC2 launch template stores reusable launch configuration, such as:

* AMI ID.
* Instance type.
* Key pair.
* Security groups.
* Network interfaces.
* Storage configuration.
* IAM instance profile.
* User data.

A launch template can reference an AMI so that EC2 instances are created with a consistent image and configuration.

| Feature | AMI | Launch Template |
|---|---|---|
| Primary purpose | Defines the instance image | Defines instance launch configuration |
| Operating system | Included through the image | References an AMI |
| Installed software | Can be included | Not stored as software |
| Instance type | Not inherently fixed | Can specify an instance type |
| Security groups | Not inherently fixed | Can specify security groups |
| Reusability | Reusable image | Reusable launch configuration |

Launch templates are particularly useful with Auto Scaling groups because they provide a consistent configuration for automatically launched instances.

# 🗁 AMI and Infrastructure Automation

AMIs are important in infrastructure automation.

Instead of configuring every EC2 instance manually, teams can build standardized images and use them in automated deployment pipelines.

Common tools and services include:

* **EC2 Image Builder:** Automates the creation, customization, testing, and distribution of AMIs.
* **Packer:** Builds machine images using automated provisioning workflows.
* **Terraform:** Can reference existing AMIs and manage EC2 infrastructure.
* **AWS CloudFormation:** Can define EC2 resources that use specified AMI IDs.
* **CI/CD pipelines:** Can automate image building, validation, and deployment.

A typical automated workflow is:

```mermaid
flowchart TD
    A["Source Configuration"] --> B["Image Build Pipeline"]
    B --> C["Install Dependencies"]
    C --> D["Apply Security Updates"]
    D --> E["Create AMI"]
    E --> F["Automated Testing"]
    F --> G{"Tests Passed?"}
    G -->|Yes| H["Publish AMI"]
    G -->|No| I["Fix Build"]
    I --> B
    H --> J["Update Deployment Configuration"]
    J --> K["Deploy EC2 Instances"]
```

This approach improves consistency, repeatability, and deployment reliability.

# 🗁 Common AMI Problems

**AMI is not visible**

Possible causes:

* The AMI belongs to another AWS Region.
* The AMI is private and has not been shared.
* The current account does not have permission to use it.
* The selected filters exclude the image.

Check the current Region and image ownership filters.

**AMI remains in pending state**

Image creation may take time because AWS must create the image and associated snapshots.

Check the AMI state:

```bash
aws ec2 describe-images \
  --image-ids ami-0123456789abcdef0 \
  --region us-east-1
```

**Cannot launch an instance from an AMI**

Possible causes:

* The AMI is not available.
* The instance type is incompatible with the AMI architecture.
* The AMI is not supported in the selected Availability Zone or Region.
* Required permissions are missing.
* An encrypted snapshot cannot be accessed.

Review the AMI properties, account permissions, and launch configuration.

**Instance fails to boot correctly**

Possible causes:

* Incorrect root volume configuration.
* Unsupported boot mode.
* Incompatible architecture.
* Incorrect operating system configuration.
* Missing boot-critical drivers.

Review the EC2 system log and instance screenshot when available.

**Cannot use a shared encrypted AMI**

Possible causes:

* The destination account lacks access to the encrypted snapshot.
* The KMS key policy does not allow the required access.
* The destination account has not been granted the necessary KMS permissions.

Review the snapshot sharing configuration and encryption key policy.

# 🗁 Practical Exercises

**Exercise: Find an AMI**

1. Open the EC2 console.
2. Navigate to AMIs.
3. Search for an Amazon Linux image.
4. Identify its AMI ID.
5. Check its architecture, root device type, and virtualization type.

**Exercise: Create a Custom AMI**

1. Launch an Ubuntu EC2 instance.
2. Install Nginx.
3. Create a simple web page.
4. Verify that the web server works.
5. Create a custom AMI.
6. Wait until the AMI becomes available.

**Exercise: Launch From a Custom AMI**

1. Select your custom AMI.
2. Launch a second EC2 instance.
3. Configure its networking and security group.
4. Connect to the new instance.
5. Verify that Nginx and your web page are already available.

**Exercise: Copy an AMI**

1. Select an existing custom AMI.
2. Copy it to another AWS Region.
3. Verify that the copied AMI becomes available.
4. Compare the source and destination AMI IDs.

**Exercise: Automate AMI Creation**

Explore EC2 Image Builder or Packer and design a repeatable image-building workflow.

# 🗁 Knowledge Check

* What is an Amazon Machine Image?
* Which components can an AMI contain?
* What is the difference between an AMI and a running EC2 instance?
* What is the difference between EBS-backed and instance store-backed AMIs?
* What is the difference between public, private, and shared AMIs?
* Why are AMI IDs Region-specific?
* How can you create a custom AMI?
* Which AWS CLI command creates an AMI from an EC2 instance?
* How can you share an AMI with another AWS account?
* What additional permissions may be required when sharing an encrypted AMI?
* What happens when an AMI is deregistered?
* What is the difference between an AMI and an EC2 launch template?
* How can EC2 Image Builder help automate image management?

# 🗁 Summary

An Amazon Machine Image is a reusable template for launching EC2 instances with a predefined operating system, software environment, and storage configuration.

Important concepts include:

* AMI components and image types.
* EBS-backed and instance store-backed images.
* Public, private, and shared AMIs.
* Custom AMI creation.
* AMI discovery and launch operations.
* Cross-Region copying.
* Cross-account sharing.
* AMI lifecycle management.
* Security and image maintenance.
* Integration with launch templates and infrastructure automation.

AMIs are a foundational component of standardized EC2 provisioning, automated deployments, and repeatable cloud infrastructure.
