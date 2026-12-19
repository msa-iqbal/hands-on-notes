# Virtual Machine Images

A virtual machine (VM) image is a reusable template that provides the operating system and initial software environment used to create virtual machine instances.

Cloud platforms use images to standardize VM deployments, simplify provisioning, reproduce environments, and support automated infrastructure management.

An image may contain an operating system, boot configuration, installed packages, system libraries, security updates, and application components.

For example, an organization can create a standardized Ubuntu Server image containing its approved security configuration, monitoring agent, runtime dependencies, and administrative tools. Every VM created from that image starts with a consistent baseline.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Explain VM images and their purpose.
* Understand image components and architecture.
* Differentiate public, private, custom, and marketplace images.
* Understand image formats and disk image concepts.
* Create and maintain reusable VM images.
* Understand image versioning and distribution.
* Apply image security and hardening practices.
* Automate VM image creation.
* Troubleshoot common image-related problems.

# 🗁 What Is a VM Image?

A VM image is a packaged representation of a virtual machine's bootable environment.

It is used as a source when creating new VM instances.

Depending on the cloud platform and image format, it may contain:

* Operating system files.
* Bootloader and boot configuration.
* System libraries.
* Installed software packages.
* Preconfigured services.
* System-level configuration.
* Partition and filesystem information.
* Metadata required by the virtualization platform.

A VM image is generally a template, not the running VM itself.

The cloud platform uses the image to initialize the VM's boot disk or equivalent storage resource.

# 🗁 Image-Based Provisioning

Image-based provisioning creates virtual machines from predefined templates rather than installing and configuring every machine manually.

```mermaid
flowchart TD
    A["Base Operating System"] --> B["Install Required Packages"]
    B --> C["Apply Security Configuration"]
    C --> D["Validate Image"]
    D --> E["Create VM Image"]
    E --> F["Publish Image"]
    F --> G["Provision VM 1"]
    F --> H["Provision VM 2"]
    F --> I["Provision VM 3"]
```

This approach improves:

* Deployment consistency.
* Provisioning speed.
* Configuration repeatability.
* Operational standardization.
* Infrastructure automation.
* Recovery and replacement procedures.

# 🗁 Components of a VM Image

A VM image may include several components.

**Operating system**

The operating system installed in the image, such as Ubuntu, Debian, Windows Server, or Red Hat Enterprise Linux.

**Bootloader**

The component responsible for loading the operating system during startup.

Examples include GRUB for many Linux systems and Windows Boot Manager for Windows.

**Filesystem**

The filesystem structure containing operating system files, application files, and configuration.

**System packages**

Installed packages, libraries, command-line utilities, and other software dependencies.

**System configuration**

Predefined settings such as time synchronization, logging, service configuration, and security policies.

**Image metadata**

Information describing the image, such as operating system family, version, architecture, creation date, and compatibility requirements.

# 🗁 Types of VM Images

Cloud providers offer several image categories.

| Image Type | Description | Typical Use |
|---|---|---|
| Public image | Published by a cloud provider or approved publisher | Standard VM creation |
| Private image | Available within a restricted account or organization | Internal workloads |
| Custom image | Created from an existing or prepared system | Standardized deployments |
| Marketplace image | Published through a cloud marketplace | Preconfigured software |
| Golden image | Approved organizational baseline | Enterprise infrastructure |
| Community image | Shared by external users or communities | Testing and specialized workloads |

The exact terminology and sharing mechanisms differ between cloud providers.

# 🗁 Public Images

Public images are made available to cloud customers by cloud providers or approved publishers.

Examples include:

* Ubuntu Server images.
* Debian images.
* Windows Server images.
* Red Hat Enterprise Linux images.
* SUSE Linux Enterprise images.

Public images simplify initial VM provisioning because they provide a ready-to-boot operating system.

Before selecting a public image, verify:

* Publisher identity.
* Operating system version.
* Architecture compatibility.
* Support lifecycle.
* Available security updates.
* Required licensing.
* Regional availability.

# 🗁 Private Images

Private images are restricted to authorized users, accounts, projects, or organizations.

They are useful when an organization wants to maintain control over its VM templates.

Typical private image use cases include:

* Internal application server images.
* Standardized development environments.
* Approved database server templates.
* Security-hardened operating system images.
* Specialized runtime environments.

Access should be controlled through the cloud provider's identity and access management system.

# 🗁 Custom Images

A custom image is created by preparing an operating system or capturing an existing VM's disk state.

Custom images allow teams to include approved software and configuration before provisioning.

For example, a custom web server image may contain:

* Ubuntu Server.
* Nginx.
* Node.js runtime.
* Monitoring agent.
* Security configuration.
* System logging configuration.
* Approved administrative utilities.

Custom images reduce repeated installation and configuration work.

However, they must be maintained as operating systems, packages, and security requirements change.

# 🗁 Golden Images

A golden image is an organization-approved VM image that acts as a standardized deployment baseline.

It is commonly used in enterprise environments where security, compliance, and operational consistency are important.

A golden image may include:

* Approved operating system release.
* Latest validated security patches.
* Standard administrative tools.
* Endpoint security software.
* Monitoring agents.
* Logging configuration.
* Organization-specific certificates.
* Approved system policies.

A typical golden image workflow:

```mermaid
flowchart TD
    A["Select Base Image"] --> B["Apply Organizational Baseline"]
    B --> C["Install Approved Software"]
    C --> D["Apply Security Hardening"]
    D --> E["Run Automated Tests"]
    E --> F{"Validation Passed?"}
    F -->|No| G["Fix Configuration"]
    G --> E
    F -->|Yes| H["Approve Image"]
    H --> I["Publish Version"]
    I --> J["Deploy VM Instances"]
```

Golden images should have an owner, version, lifecycle policy, and documented approval process.

# 🗁 Marketplace Images

Marketplace images are published by cloud providers, software vendors, and third-party publishers.

They may contain preinstalled applications such as:

* Web servers.
* Database software.
* Enterprise applications.
* Security appliances.
* Development platforms.
* Commercial software products.

Some marketplace images have additional software licensing costs.

Before deploying one, review:

* Publisher reputation.
* Software licensing.
* Supported versions.
* Included services.
* Default credentials and configuration.
* Update and support policy.
* Required network permissions.

A marketplace image should not automatically be considered secure simply because it is available in an official marketplace.

# 🗁 VM Image Formats

Virtualization platforms support different disk image formats.

Common formats include:

| Format | Description | Common Association |
|---|---|---|
| RAW | Unstructured raw disk representation | Linux virtualization |
| QCOW2 | Copy-on-write disk image format | QEMU/KVM |
| VMDK | Virtual machine disk format | VMware |
| VHD | Virtual hard disk format | Microsoft virtualization |
| VHDX | Enhanced virtual hard disk format | Hyper-V |
| VDI | VirtualBox disk image format | Oracle VirtualBox |
| AMI | Amazon Machine Image | Amazon EC2 |

These formats are not interchangeable in every environment. Conversion may be necessary when moving workloads between virtualization platforms.

# 🗁 Disk Image Concepts

VM image storage can use different allocation strategies.

**Raw disk image**

Represents disk contents without additional image-format metadata.

Advantages:

* Simple representation.
* Broad compatibility.
* Often useful for direct disk access.

Considerations:

* May consume substantial storage.
* Does not inherently provide copy-on-write features.

**Dynamically allocated disk**

A dynamically allocated disk grows as data is written, subject to its configured maximum size.

Advantages:

* Lower initial storage consumption.
* Efficient for development environments.

Considerations:

* Actual consumption grows over time.
* Storage fragmentation and performance characteristics depend on the platform.

**Fixed-size disk**

Allocates its configured storage capacity in advance.

Advantages:

* Predictable storage allocation.
* Avoids some dynamic expansion overhead.

Considerations:

* Requires more initial storage capacity.

# 🗁 Copy-on-Write Images

Copy-on-write (CoW) is a storage technique that allows a new image or disk to reference an existing base image while storing only changes separately.

This can reduce storage consumption and simplify template management.

```mermaid
flowchart TD
    A["Base Image"] --> B["VM Instance A"]
    A --> C["VM Instance B"]
    A --> D["VM Instance C"]
    B --> E["Instance A Changes"]
    C --> F["Instance B Changes"]
    D --> G["Instance C Changes"]
```

Each instance has its own writable state while sharing unchanged base data where supported.

Copy-on-write behavior depends on the storage format and virtualization platform.

# 🗁 Image Versioning

Image versioning helps organizations identify, maintain, and deploy specific image releases.

A version identifier may include:

* Operating system version.
* Image release number.
* Build date.
* Security baseline revision.
* Application stack version.

Example:

```text
ubuntu-webserver-24.04-v1
ubuntu-webserver-24.04-v2
ubuntu-webserver-24.04-v3
```

A versioned image provides a clear reference for deployment and rollback.

A good versioning strategy should:

* Use consistent naming.
* Record image creation time.
* Document installed packages.
* Record security patch levels.
* Maintain build definitions.
* Identify approved production versions.
* Retire outdated images.

Avoid modifying a published image in place when reproducible deployments are required. Create a new version instead.

# 🗁 Image Lifecycle Management

VM images require maintenance throughout their lifecycle.

Common lifecycle stages include:

1. Select a base image.
2. Build the image.
3. Validate its configuration.
4. Scan for vulnerabilities.
5. Approve the image.
6. Publish the image.
7. Deploy instances.
8. Monitor and maintain the image.
9. Release an updated version.
10. Retire obsolete versions.

```mermaid
stateDiagram-v2
    [*] --> Building
    Building --> Testing
    Testing --> Approved
    Testing --> Building: Validation failed
    Approved --> Published
    Published --> InUse
    InUse --> Updating
    Updating --> Testing
    InUse --> Deprecated
    Deprecated --> Retired
    Retired --> [*]
```

Image lifecycle management helps prevent outdated or vulnerable templates from being used in new deployments.

# 🗁 Creating a Custom Linux Image

A common approach is to prepare a Linux VM, configure it, and capture its boot disk as a reusable image.

A simplified workflow:

**Step 1: Create a base VM**

Deploy a supported Linux distribution from a trusted public image.

**Step 2: Update the operating system**

For Ubuntu or Debian:

```bash
sudo apt update
sudo apt upgrade -y
```

**Step 3: Install required packages**

Example:

```bash
sudo apt install -y \
  nginx \
  curl \
  git \
  unzip \
  ca-certificates
```

**Step 4: Configure system services**

Enable required services:

```bash
sudo systemctl enable nginx
```

Verify the service:

```bash
systemctl status nginx
```

**Step 5: Apply security configuration**

Review:

* SSH configuration.
* Firewall configuration.
* User permissions.
* Package update settings.
* Unnecessary services.
* Logging configuration.

**Step 6: Remove temporary data**

Clean package caches:

```bash
sudo apt clean
```

Remove temporary files where appropriate:

```bash
sudo rm -rf /tmp/*
```

Review logs and application data before image capture. Do not blindly delete files required by the operating system.

**Step 7: Prepare the VM for imaging**

Remove machine-specific information that should not be cloned.

For Linux systems, this may include:

* SSH host keys.
* Machine identifiers.
* Temporary credentials.
* Cloud-init instance state.
* Application secrets.
* Temporary provisioning files.

Use the cloud provider's image preparation guidance. For example, cloud-init and provider-specific guest agents may need to be prepared or reset appropriately.

**Step 8: Stop or prepare the VM**

Follow the platform's supported image-capture procedure. Some platforms support live image creation, while others require a stopped or deallocated VM.

**Step 9: Capture the image**

Create a custom image from the prepared VM or its boot disk.

**Step 10: Test the image**

Provision a new VM from the image and verify:

* Successful boot.
* Network connectivity.
* Correct operating system configuration.
* Required software availability.
* Service startup.
* Security configuration.
* Logging and monitoring.

# 🗁 Creating Images with Infrastructure as Code

Image creation can be automated using infrastructure-as-code and image-building tools.

Common tools include:

* HashiCorp Packer.
* Terraform.
* Cloud provider image-building services.
* Configuration management tools.
* CI/CD pipelines.

Packer supports building machine images for multiple platforms from reusable configuration.

Example Packer HCL template for a conceptual Ubuntu-based image build:

```hcl
packer {
  required_plugins {
    amazon = {
      source  = "github.com/hashicorp/amazon"
      version = ">= 1.0.0"
    }
  }
}

source "amazon-ebs" "ubuntu" {
  region        = "us-east-1"
  instance_type = "t3.small"

  source_ami_filter {
    filters = {
      name                = "ubuntu/images/hvm-ssd-gp3/ubuntu-noble-24.04-amd64-server-*"
      root-device-type    = "ebs"
      virtualization-type = "hvm"
    }

    owners      = ["099720109477"]
    most_recent = true
  }

  ssh_username = "ubuntu"
  ami_name     = "ubuntu-webserver-{{timestamp}}"
}

build {
  sources = [
    "source.amazon-ebs.ubuntu"
  ]

  provisioner "shell" {
    inline = [
      "sudo apt-get update",
      "sudo apt-get install -y nginx curl",
      "sudo systemctl enable nginx"
    ]
  }
}
```

This example requires a configured AWS account, credentials, Packer, and the Amazon plugin. The source image filter and region should be validated before production use.

# 🗁 Image Sharing and Distribution

Organizations may need to distribute images across accounts, projects, regions, or cloud environments.

Common distribution methods include:

* Cloud provider image-sharing permissions.
* Cross-account image sharing.
* Regional image replication.
* Image export and import.
* Centralized image repositories.
* Automated image publication pipelines.

Image sharing should follow least-privilege access.

Important considerations include:

* Who can use the image?
* Who can modify or delete it?
* Which regions need a copy?
* Are encryption keys accessible to consumers?
* Does the image contain confidential information?
* Are licensing restrictions respected?

# 🗁 Image Security

Images are a critical part of infrastructure security because every VM created from an image inherits its initial configuration.

A vulnerable image can reproduce the same weakness across many instances.

Important security practices include:

**Use trusted publishers**

Select images from verified cloud providers or approved publishers.

**Patch regularly**

Keep operating systems and installed packages updated.

**Remove secrets**

Never bake reusable passwords, private keys, API tokens, or database credentials into images.

**Apply system hardening**

Disable unnecessary services and apply approved security configurations.

**Scan images**

Use vulnerability scanning tools to identify outdated packages and known vulnerabilities.

**Restrict image access**

Limit who can create, publish, share, and delete images.

**Use encryption**

Protect image storage and associated disks using supported encryption mechanisms.

**Maintain image provenance**

Record where an image originated, how it was built, and which pipeline produced it.

# 🗁 Image Hardening Checklist

A standardized image validation process may include:

* [ ] Trusted base image selected.
* [ ] Supported operating system version.
* [ ] Security patches applied.
* [ ] Unnecessary packages removed.
* [ ] Unnecessary services disabled.
* [ ] Administrative access configured securely.
* [ ] SSH configuration reviewed.
* [ ] Firewall baseline applied.
* [ ] File permissions reviewed.
* [ ] Logging configured.
* [ ] Monitoring agent installed where required.
* [ ] Secrets removed.
* [ ] Machine-specific identity prepared for regeneration.
* [ ] Vulnerability scan completed.
* [ ] Boot test passed.
* [ ] Application validation completed.
* [ ] Image version recorded.
* [ ] Image owner and approval documented.

# 🗁 Cloud Provider Image Concepts

Different cloud providers use their own image-management terminology.

| Provider | Image Concept | Description |
|---|---|---|
| AWS | Amazon Machine Image (AMI) | Template for EC2 instances |
| Microsoft Azure | Managed Image | Image resource used for VM creation |
| Google Cloud | Compute Engine Image | Image used to create boot disks |
| VMware | VM Template | Reusable VM deployment template |
| OpenStack | Glance Image | Image managed by OpenStack Image Service |

The image creation, storage, replication, and sharing workflows vary between platforms.

# 🗁 Common Image Problems

| Problem | Possible Cause | Investigation |
|---|---|---|
| VM fails to boot | Incorrect boot configuration | Review firmware and bootloader |
| Image is not available | Region or permission restriction | Check image location and access |
| VM has incorrect network identity | Machine-specific settings were cloned | Review image preparation |
| Application does not start | Missing packages or service configuration | Inspect system services and logs |
| Image creation fails | Unsupported disk or VM state | Review provider requirements |
| VM reports insufficient disk space | Image disk size or partition configuration | Inspect partitions and filesystems |
| New VM has unexpected credentials | Credentials were embedded in the image | Review provisioning and secret handling |
| Image contains vulnerabilities | Outdated packages or operating system | Run vulnerability scans |
| Cross-account deployment fails | Sharing or encryption permissions missing | Check image and key policies |
| Image is inconsistent | Manual, undocumented changes | Rebuild from a controlled definition |

# 🗁 Best Practices

* Use trusted and supported base images.
* Maintain standardized golden images.
* Automate image builds.
* Store image definitions in version control.
* Apply security patches before publication.
* Scan images before deployment.
* Remove credentials and machine-specific secrets.
* Use clear image naming conventions.
* Maintain image version history.
* Test every new image before production use.
* Restrict image publishing and sharing permissions.
* Replicate images only where needed.
* Retire obsolete and vulnerable images.
* Keep an inventory of approved images.
* Document image ownership and maintenance responsibilities.

# 🗁 Practical Lab: Build a Reusable Ubuntu Image

This lab demonstrates the process of creating a reusable VM image with VirtualBox.

**Requirements**

* Oracle VirtualBox.
* Ubuntu Server ISO.
* Sufficient host memory and disk space.
* Basic Linux administration knowledge.

**Step 1: Create a base VM**

Create a VM named:

```text
ubuntu-golden-image
```

Install Ubuntu Server.

**Step 2: Update the operating system**

```bash
sudo apt update
sudo apt upgrade -y
```

**Step 3: Install standard packages**

```bash
sudo apt install -y \
  nginx \
  curl \
  git \
  htop \
  unzip
```

**Step 4: Configure the web server**

Create a basic web page:

```bash
echo "<h1>Golden Image Web Server</h1>" \
  | sudo tee /var/www/html/index.html
```

Enable Nginx:

```bash
sudo systemctl enable nginx
sudo systemctl start nginx
```

**Step 5: Verify the configuration**

```bash
curl http://localhost
```

Expected output:

```html
<h1>Golden Image Web Server</h1>
```

**Step 6: Prepare the image**

Review:

* Temporary files.
* SSH host keys.
* Machine identity.
* User accounts.
* Credentials.
* Application configuration.

For a production image, use the appropriate cloud-init or operating-system preparation process.

**Step 7: Shut down the VM**

```bash
sudo shutdown -h now
```

**Step 8: Clone the VM**

In VirtualBox, use the clone operation to create a separate VM based on the prepared source.

Choose a full clone when you want an independent copy of the virtual disk.

**Step 9: Start the cloned VM**

Verify that the cloned VM boots correctly.

Check the installed software:

```bash
nginx -v
curl --version
git --version
```

**Step 10: Test the web server**

```bash
curl http://localhost
```

Confirm that the cloned VM retains the intended software configuration.

**Lab Outcome**

You have created a reusable VM template and used it to provision another virtual machine with a consistent software baseline.

# 🗁 Knowledge Check

1. What is a virtual machine image?
2. How does an image differ from a running VM?
3. What components can be included in a VM image?
4. What is a public image?
5. What is a private image?
6. What is a custom image?
7. What is a golden image?
8. What is a marketplace image?
9. Why should image publishers be verified?
10. What is the purpose of image versioning?
11. What is a copy-on-write image?
12. How do RAW and QCOW2 formats differ?
13. What is the purpose of an AMI?
14. Why should secrets be removed before image capture?
15. What is image hardening?
16. Why should images be scanned for vulnerabilities?
17. What is image provenance?
18. Why should a custom image be tested before production deployment?
19. How can images be distributed across cloud regions?
20. Why should obsolete images be retired?
21. What is the role of Packer in image automation?
22. Why should image definitions be stored in version control?
23. What can happen if machine-specific identity is cloned?
24. How does a golden image improve infrastructure consistency?
25. What information should an image inventory contain?

# 🗁 Official Documentation

* [AWS AMI Documentation](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AMIs.html)
* [Azure VM Images Documentation](https://learn.microsoft.com/azure/virtual-machines/shared-image-galleries)
* [Google Cloud Compute Engine Images](https://cloud.google.com/compute/docs/images)
* [HashiCorp Packer Documentation](https://developer.hashicorp.com/packer/docs)
* [QEMU Disk Image Documentation](https://www.qemu.org/docs/master/tools/qemu-img.html)
* [Oracle VirtualBox User Manual](https://www.virtualbox.org/manual/)
* [Ubuntu Server Documentation](https://documentation.ubuntu.com/server/)
