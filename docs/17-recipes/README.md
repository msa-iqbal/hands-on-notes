# Recipes

The Recipes section of Hands-on-Notes provides practical, step-by-step guides for solving common development, system administration, infrastructure, database, deployment, and operational tasks.

Unlike conceptual documentation, these recipes focus on implementation. Each guide explains what to do, why it is necessary, which commands or configurations to use, and how to verify the result.

The recipes are organized by technology and responsibility so that individual procedures can be located and reused independently.

# 🗁 Objectives

This section aims to help you:

* Perform common Git recovery and repository maintenance operations.
* Configure and administer Linux systems.
* Manage Windows users, services, networking, and scheduled tasks.
* Build and manage containerized development environments with Docker.
* Back up, restore, and migrate databases.
* Build backend APIs and implement common backend features.
* Configure frontend projects and integrate them with APIs.
* Automate build, test, and deployment workflows.
* Deploy applications and configure cloud infrastructure.
* Manage production deployments and rollback procedures.

# 🗁 Folder Structure

```text
17-recipes/
├── README.md
├── 01-git/
├── 02-linux/
├── 03-windows/
├── 04-docker/
├── 05-database/
├── 06-backend/
├── 07-frontend/
├── 08-devops/
├── 09-cloud/
└── 10-deployment/
```

Each technology folder contains its own README and the corresponding practical recipe files.

# 🗁 Recipe Categories

|#|Topic|What You'll Learn|
|---|---|---|
|01|Git|Recovering branches and commits, rewriting history, squashing commits, removing sensitive files, resolving conflicts, tagging, and repository migration|
|02|Linux|Disk mounting, boot-time mounts, systemd services, users, SSH, firewall, Samba, cron jobs, disk management, and backups|
|03|Windows|Local users, Remote Desktop, Windows services, firewall rules, network shares, mapped drives, environment variables, and scheduled tasks|
|04|Docker|Containerizing Node.js and Python projects, Dockerfiles, Compose, persistent data, container networking, image publishing, development environments, and cleanup|
|05|Database|PostgreSQL, MySQL, MongoDB, and SQLite backups, restores, migrations, and database migration procedures|
|06|Backend|Node.js, Express, and NestJS APIs, authentication, JWT, validation, file uploads, background jobs, and API documentation|
|07|Frontend|React, Next.js, Tailwind CSS, environment configuration, API integration, authentication, form validation, and frontend deployment|
|08|DevOps|CI/CD pipelines, GitHub Actions, Docker registries, Nginx, SSL, Terraform, Ansible, and monitoring|
|09|Cloud|Application deployment to AWS, Azure, and GCP, cloud storage, databases, networking, IAM, and monitoring|
|10|Deployment|Application deployment, static sites, Docker, Nginx, systemd, domains, HTTPS, zero-downtime deployment, and rollback procedures|

# 🗁 Recommended Workflow

Follow the folders and files in their listed order.

The overall workflow progresses from source control and operating-system administration to containerization, databases, application development, infrastructure automation, cloud platforms, and production deployment.

```mermaid
flowchart TD
    A["Git"] --> B["Linux"]
    B --> C["Windows"]
    C --> D["Docker"]
    D --> E["Database"]
    E --> F["Backend"]
    F --> G["Frontend"]
    G --> H["DevOps"]
    H --> I["Cloud"]
    I --> J["Deployment"]
```

This sequence provides a structured learning path. Individual recipes can also be consulted independently when solving a specific technical problem.

# 🗁 Documentation Conventions

Every recipe should follow a consistent technical documentation approach.

**Purpose and context**

Explain the task, its intended outcome, relevant prerequisites, and situations in which the procedure is useful.

**Requirements**

Identify required software, permissions, services, tools, dependencies, and environmental assumptions.

**Implementation**

Provide commands and configuration examples in the correct execution order. Explain important parameters and distinguish commands that modify system state from commands used only for inspection.

**Verification**

Show how to confirm that the operation completed successfully. Include expected output or relevant inspection commands where appropriate.

**Troubleshooting**

Explain common failure conditions, their likely causes, and practical resolution steps.

**Best practices**

Include security considerations, operational recommendations, backup requirements, and maintainability guidance where relevant.

# 🗁 Command and Configuration Guidelines

* Use accurate commands for the specified operating system and tool.
* Identify whether commands require administrative or elevated privileges.
* Explain placeholders before using them in commands.
* Never present example passwords, tokens, or private keys as production credentials.
* Use configuration examples that can be adapted safely.
* Explain destructive operations and their effects on existing data.
* Include verification commands after important configuration changes.
* Prefer repeatable and idempotent procedures when appropriate.
* Distinguish development, staging, and production configurations.
* Mention version-specific behavior when it materially affects the procedure.

# 🗁 Security and Operational Practices

Security and reliability are part of every infrastructure and development procedure.

* Apply least-privilege access.
* Protect credentials and sensitive configuration.
* Use secure network and service configurations.
* Keep software and dependencies maintained.
* Validate backups and restoration procedures.
* Monitor important services and application health.
* Keep configuration changes documented.
* Verify firewall and access-control rules.
* Avoid exposing administrative interfaces unnecessarily.
* Plan recovery and rollback before high-impact changes.

# 🗁 Prerequisites

The following knowledge is useful throughout this section:

* Basic command-line operation.
* Git and repository fundamentals.
* Linux and Windows administration basics.
* Networking concepts, including IP addresses, DNS, ports, and firewalls.
* Programming fundamentals.
* Basic database concepts.
* HTTP and API fundamentals.
* Familiarity with configuration files and environment variables.

Some recipes require additional tools or permissions. Their individual documentation should identify those requirements.

# 🗁 Practical Learning Strategy

For each recipe:

* Read the complete procedure before executing commands.
* Understand the purpose of each important step.
* Use a test environment when experimenting with unfamiliar operations.
* Adapt placeholders to your actual environment.
* Execute commands in the documented order.
* Verify the result instead of assuming success.
* Record environment-specific changes.
* Practice recovery procedures where applicable.

# 🗁 Completion Checklist

* [ ] Complete Git recipes.
* [ ] Complete Linux administration recipes.
* [ ] Complete Windows administration recipes.
* [ ] Complete Docker recipes.
* [ ] Complete database recipes.
* [ ] Complete backend development recipes.
* [ ] Complete frontend development recipes.
* [ ] Complete DevOps recipes.
* [ ] Complete cloud infrastructure recipes.
* [ ] Complete deployment recipes.

# 🗁 Final Goal

By completing this section, you should be able to execute common software development and infrastructure operations with a clear understanding of their purpose, implementation, verification, and operational impact.

The objective is to build practical competence through repeatable procedures that can be adapted to real development environments and production systems.
