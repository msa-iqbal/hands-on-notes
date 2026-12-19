# DevOps Recipes

This section contains practical, step-by-step DevOps recipes for automating software delivery, managing infrastructure, configuring deployment environments, and operating production applications.

Each recipe focuses on a specific task and provides commands, configuration examples, implementation steps, verification procedures, troubleshooting guidance, and operational best practices.

The goal is to build practical skills for automating the software development lifecycle and maintaining reliable production infrastructure.

# 🗁 Learning Objectives

After completing this section, you should be able to:

* Understand and implement continuous integration pipelines.
* Configure continuous delivery and deployment workflows.
* Automate software builds and deployments using GitHub Actions.
* Configure and operate Docker image registries.
* Deploy applications behind an Nginx reverse proxy.
* Configure HTTPS and SSL/TLS certificates.
* Provision infrastructure using Terraform.
* Automate server configuration using Ansible.
* Implement infrastructure and application monitoring.
* Apply DevOps security and operational best practices.

# 🗁 DevOps Workflow

A typical DevOps workflow connects source control, automated testing, application builds, infrastructure provisioning, deployment, and monitoring.

```mermaid
flowchart TD
    A["Source Code"] --> B["Version Control"]
    B --> C["Continuous Integration"]
    C --> D["Automated Testing"]
    D --> E{"Tests Passed?"}
    E -->|No| F["Fix and Update Code"]
    F --> B
    E -->|Yes| G["Build Application"]
    G --> H["Build Container Image"]
    H --> I["Publish Image to Registry"]
    I --> J["Provision Infrastructure"]
    J --> K["Deploy Application"]
    K --> L["Configure Networking and Security"]
    L --> M["Monitor Production"]
    M --> N["Feedback and Improvements"]
    N --> B
```

# 🗁 DevOps Recipe Structure

The recipes are organized around common DevOps responsibilities.

| Directory | Focus |
|---|---|
| `01-setup-ci-pipeline/` | Continuous integration fundamentals and pipeline implementation |
| `02-setup-cd-pipeline/` | Continuous delivery and deployment automation |
| `03-setup-github-actions/` | GitHub Actions workflows and automation |
| `04-setup-docker-registry/` | Container image storage, publishing, and registry management |
| `05-setup-nginx-reverse-proxy/` | Reverse proxy configuration and application routing |
| `06-setup-ssl-with-nginx/` | HTTPS and SSL/TLS configuration |
| `07-setup-terraform-project/` | Infrastructure provisioning with Terraform |
| `08-setup-ansible-project/` | Configuration management and automation with Ansible |
| `09-setup-monitoring/` | Infrastructure and application monitoring |

# 🗁 Prerequisites

Before starting these recipes, you should have:

* Basic Linux command-line knowledge.
* Familiarity with Git and GitHub.
* Understanding of HTTP, HTTPS, DNS, and networking fundamentals.
* Basic Docker and containerization knowledge.
* Familiarity with application deployment.
* Basic knowledge of YAML and JSON.
* Access to a Linux development environment.
* A GitHub account for repository-based automation.

Some recipes may additionally require a cloud account, a remote Linux server, a domain name, or access to infrastructure resources.

# 🗁 Recommended Tools

| Tool | Purpose |
|---|---|
| Git | Version control |
| GitHub | Source code hosting and collaboration |
| GitHub Actions | CI/CD automation |
| Docker | Application containerization |
| Docker Registry | Container image storage |
| Nginx | Web server and reverse proxy |
| Certbot | TLS certificate automation |
| Terraform | Infrastructure as Code |
| Ansible | Configuration management |
| Prometheus | Metrics collection and monitoring |
| Grafana | Monitoring dashboards and visualization |

# 🗁 CI/CD Pipeline Architecture

Continuous integration and continuous delivery automate the process of validating, packaging, and releasing software.

```mermaid
flowchart TD
    A["Developer Commit"] --> B["Git Repository"]
    B --> C["CI Pipeline"]
    C --> D["Install Dependencies"]
    D --> E["Lint and Static Analysis"]
    E --> F["Automated Tests"]
    F --> G{"Validation Successful?"}
    G -->|No| H["Report Failure"]
    G -->|Yes| I["Build Application"]
    I --> J["Build Container Image"]
    J --> K["Push Image to Registry"]
    K --> L["CD Pipeline"]
    L --> M["Deploy to Environment"]
    M --> N["Health Checks"]
    N --> O{"Deployment Healthy?"}
    O -->|No| P["Rollback or Investigate"]
    O -->|Yes| Q["Release Successful"]
```

# 🗁 Infrastructure as Code

Infrastructure as Code (IaC) describes and manages infrastructure through machine-readable configuration files.

Instead of manually creating servers, networks, and other resources, infrastructure definitions can be version-controlled, reviewed, tested, and applied repeatedly.

```mermaid
flowchart TD
    A["Infrastructure Configuration"] --> B["Version Control"]
    B --> C["Validation and Planning"]
    C --> D["Review Changes"]
    D --> E["Apply Configuration"]
    E --> F["Cloud or Server Infrastructure"]
    F --> G["Configuration and Monitoring"]
```

Common IaC and automation responsibilities:

* Provisioning virtual machines.
* Creating cloud networks.
* Managing firewall rules.
* Configuring storage.
* Installing software.
* Managing application environments.
* Reproducing infrastructure configurations.

# 🗁 Recommended Learning Order

Follow the recipes in their directory order:

| Order | Recipe | Expected outcome |
|---|---|---|
| 1 | `01-setup-ci-pipeline.md` | Build an automated CI pipeline |
| 2 | `02-setup-cd-pipeline.md` | Automate application deployment |
| 3 | `03-setup-github-actions.md` | Create GitHub Actions workflows |
| 4 | `04-setup-docker-registry.md` | Configure and use a Docker registry |
| 5 | `05-setup-nginx-reverse-proxy.md` | Route application traffic through Nginx |
| 6 | `06-setup-ssl-with-nginx.md` | Enable HTTPS with Nginx |
| 7 | `07-setup-terraform-project.md` | Provision infrastructure using Terraform |
| 8 | `08-setup-ansible-project.md` | Automate server configuration using Ansible |
| 9 | `09-setup-monitoring.md` | Monitor infrastructure and applications |

# 🗁 Practical Projects

Use the recipes to build progressively more complete DevOps workflows.

**Automated application delivery**

* Connect a GitHub repository to a CI pipeline.
* Run automated tests.
* Build a production application.
* Publish deployment artifacts.
* Deploy the application to a server.

**Container-based deployment**

* Build a Docker image.
* Tag the image.
* Push it to a container registry.
* Pull it on a production server.
* Run the application using Docker.

**Production web infrastructure**

* Configure an Ubuntu server.
* Install and configure Nginx.
* Deploy a frontend or backend application.
* Configure a reverse proxy.
* Enable HTTPS.
* Verify application availability.

**Infrastructure automation**

* Define infrastructure using Terraform.
* Review and apply infrastructure changes.
* Configure servers using Ansible.
* Automate repeatable provisioning and configuration tasks.

**Production monitoring**

* Collect server and application metrics.
* Configure monitoring dashboards.
* Track service availability.
* Identify resource utilization problems.
* Investigate application failures.

# 🗁 DevOps Best Practices

* Automate repetitive operational tasks.
* Keep infrastructure configuration in version control.
* Use reproducible build processes.
* Separate development, staging, and production environments.
* Store credentials in secret-management systems.
* Apply least-privilege access controls.
* Use automated testing before deployment.
* Make deployment processes repeatable.
* Monitor application and infrastructure health.
* Maintain deployment and rollback procedures.
* Document infrastructure and operational changes.
* Review pipeline permissions and dependencies.
* Keep operating systems and tools updated.
* Avoid exposing sensitive information in logs.
* Test recovery and backup procedures.

# 🗁 Security Considerations

DevOps workflows interact with source code, infrastructure, credentials, deployment environments, and production systems.

Apply security controls throughout the delivery lifecycle.

| Area | Security practice |
|---|---|
| Source control | Protect important branches and review changes |
| CI/CD | Restrict workflow permissions |
| Secrets | Use dedicated secret-management mechanisms |
| Containers | Use trusted and updated base images |
| Registries | Control image publishing and access |
| Servers | Apply firewall rules and least privilege |
| HTTPS | Use valid certificates and modern TLS configuration |
| Terraform | Protect state files and sensitive variables |
| Ansible | Encrypt sensitive variables with Ansible Vault |
| Monitoring | Avoid exposing secrets in metrics and logs |

# 🗁 Completion Checklist

* [ ] Understand the DevOps lifecycle.
* [ ] Create an automated CI pipeline.
* [ ] Configure a CD pipeline.
* [ ] Build GitHub Actions workflows.
* [ ] Configure a Docker registry.
* [ ] Deploy applications behind an Nginx reverse proxy.
* [ ] Configure HTTPS with Nginx.
* [ ] Create a Terraform project.
* [ ] Automate server configuration using Ansible.
* [ ] Configure infrastructure and application monitoring.
* [ ] Apply security and access-control practices.
* [ ] Document deployment and recovery procedures.

# 🗁 Useful References

* [DevOps Roadmap](https://roadmap.sh/devops)
* [Git Documentation](https://git-scm.com/doc)
* [GitHub Actions Documentation](https://docs.github.com/en/actions)
* [Docker Documentation](https://docs.docker.com/)
* [Nginx Documentation](https://nginx.org/en/docs/)
* [Certbot Documentation](https://certbot.eff.org/)
* [Terraform Documentation](https://developer.hashicorp.com/terraform/docs)
* [Ansible Documentation](https://docs.ansible.com/)
* [Prometheus Documentation](https://prometheus.io/docs/)
* [Grafana Documentation](https://grafana.com/docs/)
