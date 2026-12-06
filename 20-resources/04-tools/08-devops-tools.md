# DevOps Tools

DevOps tools support collaboration between software development and IT operations teams by automating software delivery, infrastructure management, deployment, monitoring, and operational processes.

They help organizations build repeatable workflows, reduce manual work, improve deployment reliability, and maintain consistent environments across development, testing, staging, and production.

DevOps is not a single tool or technology. It is a combination of practices, automation, cultural principles, and tools that support the complete software delivery lifecycle.

# 🗁 DevOps Lifecycle

The DevOps lifecycle is a continuous process involving planning, development, integration, testing, release, deployment, operation, and monitoring.

```mermaid
flowchart LR
    A["Plan"] --> B["Code"]
    B --> C["Build"]
    C --> D["Test"]
    D --> E["Release"]
    E --> F["Deploy"]
    F --> G["Operate"]
    G --> H["Monitor"]
    H --> A
```

# 🗁 DevOps Tool Categories

| Category | Purpose | Common Tools |
|---|---|---|
| Version Control | Manage source code and collaboration | Git, GitHub, GitLab |
| CI/CD | Automate building, testing, and deployment | Jenkins, GitHub Actions, GitLab CI |
| Containers | Package and run applications | Docker, Podman |
| Container Orchestration | Manage containerized applications | Kubernetes, Docker Swarm |
| Configuration Management | Automate system configuration | Ansible, Puppet, Chef |
| Infrastructure as Code | Provision infrastructure through code | Terraform, OpenTofu, Pulumi |
| Package Management | Manage software dependencies and packages | Helm, npm, apt |
| Artifact Management | Store and distribute build artifacts | Nexus, Artifactory |
| Monitoring | Measure system health and performance | Prometheus, Zabbix |
| Observability | Analyze logs, metrics, and traces | Grafana, OpenTelemetry |
| Log Management | Collect and analyze logs | Loki, Elasticsearch |
| Secrets Management | Store and distribute sensitive values | HashiCorp Vault, SOPS |
| Security | Identify vulnerabilities and misconfigurations | Trivy, Checkov, SonarQube |
| Deployment | Manage application releases | Argo CD, Flux |
| Collaboration | Coordinate development and operations | Jira, Mattermost |

# 🗁 Version Control and Source Code Management

Version control systems track changes to source code and infrastructure definitions. They allow teams to collaborate, review modifications, maintain project history, and recover previous versions.

**Git**

Git is a distributed version control system used to track changes in source code and other files.

Common capabilities:

* Local and remote repositories.
* Branching and merging.
* Commit history.
* Conflict resolution.
* Tags and releases.
* Distributed collaboration.

Common commands:

```bash
git init
git clone https://github.com/example/project.git
git status
git add .
git commit -m "Add deployment configuration"
git push
git pull
git branch
git switch -c feature/new-feature
```

Official documentation: <https://git-scm.com/doc>

**GitHub**

GitHub is a platform for hosting Git repositories and collaborating on software projects.

Common DevOps capabilities:

* Pull requests and code reviews.
* GitHub Actions.
* Issue tracking.
* Release management.
* Repository security features.
* Package hosting.

Official documentation: <https://docs.github.com/>

**GitLab**

GitLab provides source code management, CI/CD pipelines, issue tracking, security scanning, and DevOps lifecycle management.

Official documentation: <https://docs.gitlab.com/>

**Bitbucket**

Bitbucket provides Git repository hosting and integrates with Atlassian development and CI/CD tools.

Official documentation: <https://support.atlassian.com/bitbucket-cloud/>

# 🗁 CI/CD Tools

Continuous Integration and Continuous Delivery or Deployment automate the process of building, testing, packaging, and releasing software.

### 🖆 Jenkins

Jenkins is an open-source automation server used to build CI/CD pipelines.

Common capabilities:

* Pipeline as Code.
* Plugin ecosystem.
* Distributed build agents.
* Automated testing.
* Build and deployment automation.
* Integration with source control systems.

Example Jenkins Pipeline:

```groovy
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'npm ci'
            }
        }

        stage('Test') {
            steps {
                sh 'npm test'
            }
        }

        stage('Build') {
            steps {
                sh 'npm run build'
            }
        }
    }
}
```

Official documentation: <https://www.jenkins.io/doc/>

### 🖆 GitHub Actions

GitHub Actions is a workflow automation platform integrated into GitHub repositories.

Common capabilities:

* Event-driven workflows.
* Automated builds and tests.
* Deployment automation.
* Reusable workflows.
* Marketplace actions.
* Environment and secret management.

Example workflow:

```yaml
name: Node.js CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test

      - name: Build application
        run: npm run build
```

Official documentation: <https://docs.github.com/en/actions>

### 🖆 GitLab CI/CD

GitLab CI/CD provides pipeline automation through a `.gitlab-ci.yml` configuration file.

Example:

```yaml
stages:
  - install
  - test
  - build

install:
  stage: install
  script:
    - npm ci

test:
  stage: test
  script:
    - npm test

build:
  stage: build
  script:
    - npm run build
```

Official documentation: <https://docs.gitlab.com/ci/>

### 🖆 CircleCI

CircleCI is a CI/CD platform for automating builds, tests, and deployments.

Official documentation: <https://circleci.com/docs/>

### 🖆 Azure Pipelines

Azure Pipelines is Microsoft's CI/CD service for building, testing, and deploying applications across different platforms.

Official documentation: <https://learn.microsoft.com/en-us/azure/devops/pipelines/>

### 🖆 Buildkite

Buildkite provides a platform for running CI/CD pipelines using self-hosted or managed build agents.

Official documentation: <https://buildkite.com/docs>

# 🗁 Containerization Tools

Containerization packages applications and their dependencies into isolated, portable environments.

### 🖆 Docker

Docker is a platform for building, distributing, and running containerized applications.

Common components:

* Docker Engine.
* Docker CLI.
* Dockerfile.
* Docker Images.
* Docker Containers.
* Docker Compose.
* Docker Hub.

Common commands:

```bash
docker version
docker info
docker images
docker ps
docker ps -a
docker pull nginx
docker run -d -p 8080:80 nginx
docker logs <container>
docker exec -it <container> sh
docker stop <container>
docker rm <container>
```

Official documentation: <https://docs.docker.com/>

### 🖆 Podman

Podman is a container engine that supports OCI containers and images. It can run containers without requiring a central daemon and supports rootless operation.

Common commands:

```bash
podman version
podman images
podman ps
podman pull nginx
podman run -d -p 8080:80 nginx
podman logs <container>
podman stop <container>
```

Official documentation: <https://docs.podman.io/>

### 🖆 Buildah

Buildah is a tool for building OCI-compatible container images. It can build images without requiring a Docker daemon.

Official documentation: <https://buildah.io/>

### 🖆 Skopeo

Skopeo inspects, copies, and manages container images between registries and other supported storage locations.

Official documentation: <https://github.com/containers/skopeo>

### 🖆 Containerd

containerd is an industry-standard container runtime used to manage container lifecycle operations.

Official documentation: <https://containerd.io/>

# 🗁 Container Orchestration Tools

Container orchestration platforms automate deployment, scaling, networking, and management of containerized workloads.

### 🖆 Kubernetes

Kubernetes is an open-source container orchestration platform for managing distributed containerized applications.

Common capabilities:

* Automated scheduling.
* Deployment management.
* Horizontal scaling.
* Service discovery.
* Load balancing.
* Self-healing.
* Configuration and secret management.
* Storage orchestration.

Common commands:

```bash
kubectl version
kubectl cluster-info
kubectl get nodes
kubectl get pods
kubectl get deployments
kubectl get services
kubectl describe pod <pod-name>
kubectl logs <pod-name>
kubectl apply -f deployment.yaml
kubectl delete -f deployment.yaml
```

Official documentation: <https://kubernetes.io/docs/>

### 🖆 Helm

Helm is a package manager for Kubernetes. It uses charts to define, install, upgrade, and manage Kubernetes applications.

Common commands:

```bash
helm version
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
helm search repo nginx
helm install my-release bitnami/nginx
helm list
helm upgrade my-release bitnami/nginx
helm uninstall my-release
```

Official documentation: <https://helm.sh/docs/>

### 🖆 Kustomize

Kustomize customizes Kubernetes configuration files without requiring templates. It supports overlays and reusable configuration bases.

Common command:

```bash
kubectl apply -k ./overlays/production
```

Official documentation: <https://kubectl.docs.kubernetes.io/>

### 🖆 Docker Swarm

Docker Swarm is Docker's native container orchestration solution for managing services across a cluster of Docker nodes.

Official documentation: <https://docs.docker.com/engine/swarm/>

# 🗁 Infrastructure as Code Tools

Infrastructure as Code (IaC) manages infrastructure through declarative or programmatic configuration files.

It makes infrastructure repeatable, reviewable, version-controlled, and easier to automate.

### 🖆 Terraform

Terraform is an infrastructure as code tool that provisions and manages infrastructure through declarative configuration.

Common capabilities:

* Provider-based resource management.
* Declarative configuration.
* Execution plans.
* State management.
* Reusable modules.
* Infrastructure lifecycle management.

Example:

```hcl
terraform {
  required_providers {
    docker = {
      source = "kreuzwerker/docker"
    }
  }
}

provider "docker" {}

resource "docker_image" "nginx" {
  name = "nginx:latest"
}

resource "docker_container" "web" {
  name  = "web-server"
  image = docker_image.nginx.image_id

  ports {
    internal = 80
    external = 8080
  }
}
```

Common commands:

```bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
terraform show
terraform destroy
```

Official documentation: <https://developer.hashicorp.com/terraform/docs>

### 🖆 OpenTofu

OpenTofu is an open-source infrastructure as code tool that supports Terraform-compatible configuration workflows.

Official documentation: <https://opentofu.org/docs/>

### 🖆 Pulumi

Pulumi allows infrastructure to be defined using general-purpose programming languages such as TypeScript, Python, Go, and C#.

Official documentation: <https://www.pulumi.com/docs/>

### 🖆 AWS CloudFormation

AWS CloudFormation provisions and manages AWS resources through infrastructure templates.

Official documentation: <https://docs.aws.amazon.com/cloudformation/>

### 🖆 AWS CDK

AWS Cloud Development Kit allows developers to define AWS infrastructure using supported programming languages.

Official documentation: <https://docs.aws.amazon.com/cdk/>

### 🖆 Ansible

Ansible is an automation platform used for configuration management, application deployment, and infrastructure automation.

Official documentation: <https://docs.ansible.com/>

# 🗁 Configuration Management Tools

Configuration management tools maintain consistent system configuration across servers and environments.

### 🖆 Ansible

Ansible is an agentless automation tool that commonly connects to Linux servers through SSH and Windows hosts through supported remote management protocols.

Common capabilities:

* Playbooks.
* Inventory management.
* Roles and collections.
* Configuration management.
* Application deployment.
* Task automation.

Example playbook:

```yaml
---
- name: Configure web server
  hosts: webservers
  become: true

  tasks:
    - name: Install Nginx
      ansible.builtin.package:
        name: nginx
        state: present

    - name: Ensure Nginx is running
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
```

Run a playbook:

```bash
ansible-playbook -i inventory.ini site.yml
```

### 🖆 Puppet

Puppet is a configuration management platform that defines and enforces the desired state of systems.

Official documentation: <https://help.puppet.com/>

### 🖆 Chef

Chef automates infrastructure configuration using code-based recipes and cookbooks.

Official documentation: <https://docs.chef.io/>

### 🖆 Salt

Salt provides remote execution, configuration management, and event-driven infrastructure automation.

Official documentation: <https://docs.saltproject.io/>

# 🗁 Infrastructure Provisioning and Environment Management

These tools support infrastructure provisioning, environment creation, and deployment workflows.

**Vagrant**

Vagrant automates the creation and management of reproducible development environments.

Official documentation: <https://developer.hashicorp.com/vagrant/docs>

**Packer**

Packer automates the creation of machine images for supported platforms.

Official documentation: <https://developer.hashicorp.com/packer/docs>

**Crossplane**

Crossplane extends Kubernetes to manage external infrastructure resources through Kubernetes-style APIs.

Official documentation: <https://docs.crossplane.io/>

**Vagrant and Packer** are useful for reproducible environments and machine image creation, while Terraform, OpenTofu, and Pulumi focus on infrastructure provisioning and lifecycle management.

# 🗁 Artifact and Package Management Tools

Artifact repositories store and distribute build outputs, container images, libraries, and other software packages.

### 🖆 JFrog Artifactory

Artifactory is an artifact repository manager supporting multiple package formats and container registries.

Official documentation: <https://jfrog.com/help/>

### 🖆 Sonatype Nexus Repository

Nexus Repository manages software components and artifacts for development and deployment workflows.

Official documentation: <https://help.sonatype.com/en/sonatype-nexus-repository.html>

### 🖆 GitHub Packages

GitHub Packages hosts and distributes packages alongside GitHub source repositories.

Official documentation: <https://docs.github.com/en/packages>

### 🖆 Harbor

Harbor is an open-source container registry that provides image management, access control, vulnerability scanning integrations, and replication.

Official documentation: <https://goharbor.io/docs/>

# 🗁 Deployment and GitOps Tools

Deployment tools automate application releases, while GitOps tools use Git repositories as the source of truth for desired infrastructure and application state.

### 🖆 Argo CD

Argo CD is a declarative GitOps continuous delivery tool for Kubernetes.

Common capabilities:

* Git-based desired state.
* Application synchronization.
* Deployment health assessment.
* Drift detection.
* Rollback support.
* Web interface and CLI.

Official documentation: <https://argo-cd.readthedocs.io/>

### 🖆 Flux CD

Flux is a GitOps toolkit for keeping Kubernetes clusters synchronized with version-controlled configuration.

Official documentation: <https://fluxcd.io/docs/>

### 🖆 Spinnaker

Spinnaker is a continuous delivery platform designed for multi-cloud application deployments.

Official documentation: <https://spinnaker.io/docs/>

### 🖆 Octopus Deploy

Octopus Deploy automates application deployments and release management across environments.

Official documentation: <https://octopus.com/docs/>

# 🗁 Monitoring and Metrics Tools

Monitoring tools collect and display information about infrastructure, applications, and services.

They help teams detect failures, measure resource usage, and identify operational problems.

### 🖆 Prometheus

Prometheus is an open-source monitoring and alerting toolkit designed for collecting and querying time-series metrics.

Common capabilities:

* Metrics collection.
* PromQL query language.
* Service discovery.
* Alerting integration.
* Time-series storage.
* Exporter ecosystem.

Example PromQL query:

```promql
rate(http_requests_total[5m])
```

Official documentation: <https://prometheus.io/docs/>

### 🖆 Grafana

Grafana is an observability and visualization platform used to build dashboards and explore metrics, logs, and traces from supported data sources.

Common capabilities:

* Dashboards.
* Alerting.
* Metrics visualization.
* Log exploration.
* Trace exploration.
* Data source integrations.

Official documentation: <https://grafana.com/docs/>

### 🖆 Zabbix

Zabbix is an enterprise monitoring platform for servers, networks, applications, and infrastructure.

Common capabilities:

* Agent-based monitoring.
* SNMP monitoring.
* Network discovery.
* Alerting.
* Dashboards.
* Historical data analysis.

Official documentation: <https://www.zabbix.com/documentation>

### 🖆 Nagios

Nagios is an infrastructure monitoring system used to monitor hosts, services, and network resources.

Official documentation: <https://www.nagios.org/documentation/>

### 🖆 Icinga

Icinga is an infrastructure monitoring platform supporting monitoring, alerting, and visualization.

Official documentation: <https://icinga.com/docs/>

### 🖆 Netdata

Netdata provides real-time infrastructure and application monitoring with detailed system metrics.

Official documentation: <https://learn.netdata.cloud/>

# 🗁 Logging and Log Management Tools

Logging tools collect, store, search, and analyze application and infrastructure logs.

### 🖆 Elastic Stack

The Elastic Stack includes Elasticsearch, Logstash, Kibana, and related components.

Common roles:

* Elasticsearch: Search and analytics engine.
* Logstash: Data collection and processing pipeline.
* Kibana: Data exploration and visualization.
* Beats: Lightweight data shippers.

Official documentation: <https://www.elastic.co/guide/>

### 🖆 Grafana Loki

Loki is a log aggregation system designed to integrate with Grafana and its observability ecosystem.

Official documentation: <https://grafana.com/docs/loki/latest/>

### 🖆 Fluent Bit

Fluent Bit is a lightweight log processor and forwarder for collecting and routing logs.

Official documentation: <https://docs.fluentbit.io/>

### 🖆 Fluentd

Fluentd is an open-source data collector that unifies log collection and processing.

Official documentation: <https://docs.fluentd.org/>

### 🖆 Graylog

Graylog is a centralized log management platform for collecting, searching, and analyzing log data.

Official documentation: <https://go2docs.graylog.org/>

# 🗁 Distributed Tracing and Observability Tools

Distributed tracing helps developers understand requests that travel across multiple services.

Observability commonly combines three major telemetry signals:

| Signal | Purpose |
|---|---|
| Metrics | Measure numerical system behavior |
| Logs | Record discrete events and application messages |
| Traces | Track request execution across services |

**OpenTelemetry**

OpenTelemetry is an open-source observability framework for generating, collecting, and exporting telemetry data.

Official documentation: <https://opentelemetry.io/docs/>

**Jaeger**

Jaeger is a distributed tracing platform used to monitor and troubleshoot distributed systems.

Official documentation: <https://www.jaegertracing.io/docs/>

**Grafana Tempo**

Tempo is a distributed tracing backend that integrates with Grafana.

Official documentation: <https://grafana.com/docs/tempo/latest/>

**Zipkin**

Zipkin is a distributed tracing system for collecting and analyzing timing data from distributed applications.

Official documentation: <https://zipkin.io/>

# 🗁 Alerting and Incident Management Tools

Alerting tools notify teams when monitored systems cross defined thresholds or when important operational events occur.

**Alertmanager**

Prometheus Alertmanager handles alerts generated by Prometheus. It supports grouping, routing, silencing, and notification integrations.

Official documentation: <https://prometheus.io/docs/alerting/latest/alertmanager/>

**PagerDuty**

PagerDuty supports incident response, alert routing, on-call scheduling, and operational workflows.

Official documentation: <https://support.pagerduty.com/>

**Opsgenie**

Opsgenie provides alerting and incident management capabilities. Its availability and product lifecycle should be checked when selecting it for a new deployment.

Official information: <https://www.atlassian.com/software/opsgenie>

**Grafana OnCall**

Grafana OnCall provides on-call management and alert escalation workflows. Check the current product lifecycle and deployment options before adopting it.

Official information: <https://grafana.com/products/oncall/>

# 🗁 Secrets and Configuration Management Tools

Secrets management systems securely store and distribute credentials, API keys, certificates, and other sensitive configuration values.

### 🖆 HashiCorp Vault

Vault is a secrets management platform that provides secure storage, access control, dynamic secrets, and encryption services.

Common capabilities:

* Secret storage.
* Dynamic credentials.
* Authentication methods.
* Access policies.
* Encryption as a service.
* Audit logging.

Official documentation: <https://developer.hashicorp.com/vault/docs>

### 🖆 SOPS

SOPS is a tool for encrypting structured configuration files, including YAML, JSON, and other supported formats.

Official documentation: <https://github.com/getsops/sops>

### 🖆 Mozilla sops and age

age is a simple file encryption tool often used with SOPS to encrypt secrets in version-controlled configuration.

Official documentation: <https://github.com/FiloSottile/age>

### 🖆 External Secrets Operator

External Secrets Operator integrates external secret management systems with Kubernetes.

Official documentation: <https://external-secrets.io/latest/>

### 🖆 Sealed Secrets

Sealed Secrets allows encrypted Kubernetes secrets to be stored safely in a Git repository and decrypted by a controller inside the cluster.

Official documentation: <https://github.com/bitnami-labs/sealed-secrets>

# 🗁 DevSecOps and Infrastructure Security Tools

DevSecOps integrates security practices into development and operations workflows.

### 🖆 SonarQube

SonarQube analyzes source code for bugs, code smells, and security vulnerabilities.

Official documentation: <https://docs.sonarsource.com/sonarqube/>

### 🖆 Trivy

Trivy scans container images, filesystems, repositories, and other supported targets for vulnerabilities and misconfigurations.

Example:

```bash
trivy image nginx:latest
```

Official documentation: <https://trivy.dev/latest/>

### 🖆 Checkov

Checkov analyzes infrastructure as code for security and compliance misconfigurations.

Official documentation: <https://www.checkov.io/>

### 🖆 Terrascan

Terrascan performs static analysis of infrastructure as code to identify security and compliance risks.

Official repository: <https://github.com/tenable/terrascan>

### 🖆 Hadolint

Hadolint analyzes Dockerfiles and identifies common mistakes and best-practice violations.

Example:

```bash
hadolint Dockerfile
```

Official repository: <https://github.com/hadolint/hadolint>

### 🖆 Gitleaks

Gitleaks detects secrets such as API keys and passwords in Git repositories and files.

Official documentation: <https://github.com/gitleaks/gitleaks>

### 🖆 OWASP Dependency-Check

OWASP Dependency-Check identifies publicly disclosed vulnerabilities in project dependencies.

Official documentation: <https://owasp.org/www-project-dependency-check/>

# 🗁 Network and Infrastructure Troubleshooting Tools

Network diagnostic tools help engineers investigate connectivity, DNS resolution, routing, latency, and infrastructure problems.

**ping**

Checks network reachability and round-trip response time.

```bash
ping example.com
```

**traceroute**

Displays the network path taken by packets toward a destination.

```bash
traceroute example.com
```

**mtr**

Combines route tracing and ongoing packet-loss measurements.

```bash
mtr example.com
```

**dig**

Queries DNS records and helps troubleshoot name resolution.

```bash
dig example.com
dig example.com MX
dig example.com NS
```

**nslookup**

Performs DNS queries.

```bash
nslookup example.com
```

**ss**

Displays socket and network connection information on Linux.

```bash
ss -tulpn
```

**tcpdump**

Captures and analyzes network packets.

```bash
sudo tcpdump -i eth0
```

**Wireshark**

Provides graphical network protocol analysis and packet inspection.

Official documentation: <https://www.wireshark.org/docs/>

**Nmap**

Scans networks and hosts to discover services and identify exposed ports.

```bash
nmap -sV 192.168.1.10
```

Official documentation: <https://nmap.org/book/>

# 🗁 Remote Access and Infrastructure Administration Tools

These tools support remote server administration, infrastructure management, and secure operational access.

**OpenSSH**

OpenSSH provides secure remote login, command execution, file transfer, and tunneling.

```bash
ssh user@server.example.com
```

Copy files:

```bash
scp backup.tar.gz user@server.example.com:/home/user/
```

Official documentation: <https://www.openssh.com/manual.html>

**Ansible**

Ansible can manage remote systems through automated tasks and playbooks.

**MobaXterm**

MobaXterm provides remote computing tools, including SSH, terminal sessions, and file transfer capabilities.

Official website: <https://mobaxterm.mobatek.net/>

**Termius**

Termius is an SSH client for managing remote server connections across supported platforms.

Official website: <https://termius.com/>

**Teleport**

Teleport provides identity-based access to infrastructure, servers, Kubernetes clusters, and other resources.

Official documentation: <https://goteleport.com/docs/>

# 🗁 Cloud DevOps Tools

Cloud providers offer managed services for CI/CD, monitoring, infrastructure provisioning, and container orchestration.

| Provider | DevOps Services and Tools |
|---|---|
| AWS | CodeBuild, CodePipeline, CloudFormation, CloudWatch, ECR, ECS, EKS |
| Microsoft Azure | Azure Pipelines, Azure Monitor, Azure Container Registry, AKS |
| Google Cloud | Cloud Build, Cloud Deploy, Cloud Monitoring, Artifact Registry, GKE |
| DigitalOcean | App Platform, Container Registry, Kubernetes |
| Oracle Cloud | Resource Manager, Container Engine for Kubernetes, Monitoring |

Official cloud documentation:

* AWS: <https://docs.aws.amazon.com/>
* Microsoft Azure: <https://learn.microsoft.com/azure/>
* Google Cloud: <https://cloud.google.com/docs>
* DigitalOcean: <https://docs.digitalocean.com/>
* Oracle Cloud: <https://docs.oracle.com/en-us/iaas/>

# 🗁 Local Development and Environment Tools

Local development tools help create reproducible environments before applications are deployed to shared infrastructure.

**Vagrant**

Creates and manages virtual machine-based development environments.

**Docker Compose**

Defines and runs multi-container applications using a Compose configuration file.

Example:

```yaml
services:
  web:
    image: nginx:latest
    ports:
      - "8080:80"

  redis:
    image: redis:alpine
```

Start services:

```bash
docker compose up -d
```

Stop services:

```bash
docker compose down
```

Official documentation: <https://docs.docker.com/compose/>

**Dev Containers**

Development Containers define consistent development environments using container configurations. They are supported by tools such as Visual Studio Code.

Official documentation: <https://containers.dev/>

**Minikube**

Minikube runs a local Kubernetes cluster for learning and development.

Official documentation: <https://minikube.sigs.k8s.io/docs/>

**Kind**

Kind runs Kubernetes clusters using Docker container nodes.

Official documentation: <https://kind.sigs.k8s.io/>

# 🗁 GitOps Workflow

GitOps uses a Git repository as the source of truth for the desired state of applications and infrastructure.

A GitOps controller continuously compares the desired state stored in Git with the actual cluster state and reconciles differences.

```mermaid
flowchart TD
    A["Developer Changes Configuration"] --> B["Git Commit"]
    B --> C["Pull Request Review"]
    C --> D["Merge to Main Branch"]
    D --> E["Git Repository Updated"]
    E --> F["GitOps Controller Detects Change"]
    F --> G["Compare Desired and Actual State"]
    G --> H["Reconcile Cluster"]
    H --> I["Application Running"]
    I --> J["Report Health and Drift"]
    J --> G
```

Common GitOps tools include Argo CD and Flux.

# 🗁 DevOps Pipeline Architecture

A complete DevOps pipeline connects source control, automated testing, image building, artifact storage, deployment, and monitoring.

```mermaid
flowchart TD
    A["Source Code Repository"] --> B["CI Pipeline"]
    B --> C["Build Application"]
    C --> D["Run Automated Tests"]
    D --> E["Security and Quality Checks"]
    E --> F["Build Container Image"]
    F --> G["Container Registry"]
    G --> H["CD or GitOps Controller"]
    H --> I["Kubernetes or Server Deployment"]
    I --> J["Application Monitoring"]
    J --> K["Logs, Metrics, and Traces"]
    K --> L["Feedback to Development Team"]
```

# 🗁 Choosing the Right DevOps Tools

Tool selection should consider technical requirements, team expertise, operational complexity, licensing, integration capabilities, and long-term maintenance.

| Requirement | Recommended Starting Tools |
|---|---|
| Source Control | Git, GitHub, GitLab |
| CI/CD | GitHub Actions, GitLab CI, Jenkins |
| Containers | Docker, Podman |
| Kubernetes | Kubernetes, Helm, Kustomize |
| Infrastructure as Code | Terraform, OpenTofu, Pulumi |
| Configuration Management | Ansible, Puppet, Chef |
| Artifact Registry | Harbor, Nexus, Artifactory |
| GitOps | Argo CD, Flux |
| Metrics Monitoring | Prometheus, Zabbix |
| Dashboards | Grafana |
| Log Management | Loki, Elastic Stack |
| Distributed Tracing | OpenTelemetry, Jaeger, Tempo |
| Secrets Management | Vault, SOPS |
| Container Security | Trivy |
| IaC Security | Checkov |
| Code Quality | SonarQube |
| Network Diagnostics | Wireshark, tcpdump, mtr |
| Remote Administration | OpenSSH, Teleport |

# 🗁 DevOps Best Practices

* Store application code and infrastructure configuration in version control.
* Automate repeatable build, test, and deployment processes.
* Use CI pipelines to validate every important code change.
* Keep development, staging, and production environments consistent.
* Prefer declarative infrastructure definitions where practical.
* Use immutable and versioned build artifacts.
* Pin important dependency and container image versions.
* Use container registries to manage and distribute images.
* Apply least-privilege access to infrastructure and automation accounts.
* Store secrets in dedicated secret management systems.
* Never commit passwords, private keys, or production credentials to source control.
* Introduce security scanning throughout the delivery pipeline.
* Monitor applications and infrastructure continuously.
* Centralize logs and collect useful operational metrics.
* Use distributed tracing for complex service architectures.
* Define deployment and rollback procedures.
* Use health checks and readiness checks for services.
* Review infrastructure changes before applying them.
* Maintain backups and test recovery procedures.
* Document operational processes and incident response procedures.
* Regularly update tools, plugins, runners, and dependencies.
* Avoid unnecessary tool complexity and overlapping platforms.

# 🗁 Practical DevOps Learning Checklist

### 🖆 Version Control and Automation

* [ ] Understand Git workflows and branching.
* [ ] Create and manage remote repositories.
* [ ] Configure a basic CI pipeline.
* [ ] Automate dependency installation and testing.
* [ ] Build and publish an application artifact.

### 🖆 Containers and Orchestration

* [ ] Build an application image with Docker.
* [ ] Run and inspect containers.
* [ ] Manage multi-container applications with Docker Compose.
* [ ] Push images to a container registry.
* [ ] Deploy an application to Kubernetes.
* [ ] Manage Kubernetes applications with Helm.

### 🖆 Infrastructure and Configuration

* [ ] Provision infrastructure using Terraform or OpenTofu.
* [ ] Write Ansible playbooks.
* [ ] Manage configuration through version control.
* [ ] Understand infrastructure state and drift.
* [ ] Create reproducible environments.

### 🖆 Monitoring and Operations

* [ ] Configure Prometheus metrics collection.
* [ ] Create Grafana dashboards.
* [ ] Centralize application logs.
* [ ] Configure alerting rules.
* [ ] Understand distributed tracing.
* [ ] Practice troubleshooting network and server problems.

### 🖆 Security and Delivery

* [ ] Scan container images for vulnerabilities.
* [ ] Check infrastructure configuration for security issues.
* [ ] Store secrets securely.
* [ ] Implement deployment approvals where required.
* [ ] Test application rollback procedures.
* [ ] Integrate quality checks into CI/CD.

# 🗁 Official Resources

| Tool | Official Resource |
|---|---|
| Git | <https://git-scm.com/doc> |
| GitHub Actions | <https://docs.github.com/en/actions> |
| GitLab CI/CD | <https://docs.gitlab.com/ci/> |
| Jenkins | <https://www.jenkins.io/doc/> |
| Docker | <https://docs.docker.com/> |
| Podman | <https://docs.podman.io/> |
| Kubernetes | <https://kubernetes.io/docs/> |
| Helm | <https://helm.sh/docs/> |
| Terraform | <https://developer.hashicorp.com/terraform/docs> |
| OpenTofu | <https://opentofu.org/docs/> |
| Pulumi | <https://www.pulumi.com/docs/> |
| Ansible | <https://docs.ansible.com/> |
| Puppet | <https://help.puppet.com/> |
| Chef | <https://docs.chef.io/> |
| Packer | <https://developer.hashicorp.com/packer/docs> |
| Harbor | <https://goharbor.io/docs/> |
| Argo CD | <https://argo-cd.readthedocs.io/> |
| Flux | <https://fluxcd.io/docs/> |
| Prometheus | <https://prometheus.io/docs/> |
| Grafana | <https://grafana.com/docs/> |
| Zabbix | <https://www.zabbix.com/documentation> |
| OpenTelemetry | <https://opentelemetry.io/docs/> |
| HashiCorp Vault | <https://developer.hashicorp.com/vault/docs> |
| Trivy | <https://trivy.dev/latest/> |
| SonarQube | <https://docs.sonarsource.com/sonarqube/> |
| Wireshark | <https://www.wireshark.org/docs/> |
| OpenSSH | <https://www.openssh.com/manual.html> |

# 🗁 Summary

DevOps tools automate and improve the software delivery lifecycle, from source control and continuous integration to infrastructure provisioning, deployment, monitoring, and incident response.

A practical DevOps environment combines version control, CI/CD automation, containers, infrastructure as code, configuration management, observability, and security tools. The best toolchain is one that solves real operational problems while remaining maintainable, secure, and understandable to the team.
