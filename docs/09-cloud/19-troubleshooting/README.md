# Cloud Troubleshooting

Cloud troubleshooting is the systematic process of identifying, diagnosing, resolving, and preventing problems in cloud infrastructure, applications, networking, storage, databases, security, and managed services.

Cloud environments introduce distributed dependencies. A single application failure may involve several components, including compute instances, network routes, DNS, IAM policies, databases, APIs, and external services.

Effective troubleshooting requires a structured methodology, reliable observability, and an understanding of how cloud resources interact.

### 🖆 Learning Objectives

By the end of this section, you should be able to:

* Apply a systematic cloud troubleshooting methodology.
* Identify infrastructure and application failures.
* Diagnose compute, storage, database, and networking problems.
* Investigate IAM and security-related failures.
* Analyze monitoring alerts and application logs.
* Troubleshoot AWS, Azure, and Google Cloud environments.
* Use command-line tools to investigate cloud resources.
* Identify root causes instead of treating symptoms.
* Document incidents and implement preventive actions.

# 🗁 Cloud Troubleshooting Fundamentals

### 🖆 Common Cloud Failure Categories

| Category | Common Problems |
|---|---|
| Compute | VM unavailable, CPU saturation, memory exhaustion |
| Storage | Disk full, inaccessible volume, storage latency |
| Database | Connection failures, slow queries, authentication errors |
| Networking | Connectivity failure, packet loss, routing problems |
| DNS | Incorrect records, resolution failures, propagation issues |
| IAM | Access denied, missing permissions, expired credentials |
| Security | Unauthorized access, policy violations, suspicious activity |
| Serverless | Function errors, throttling, timeout, cold starts |
| Monitoring | Missing metrics, broken alerts, logging failures |
| Provider services | Regional outages, quota limits, service degradation |

### 🖆 Symptoms vs Root Causes

A symptom is an observable indication of a problem. A root cause is the underlying condition that produces it.

Example:

| Symptom | Possible Root Cause |
|---|---|
| Website unavailable | Failed application instance |
| API returns HTTP 500 | Unhandled application exception |
| API returns HTTP 403 | Authorization policy |
| Database timeout | Connection exhaustion |
| Slow application | CPU saturation or slow database queries |
| File upload fails | Storage permissions or capacity |
| VM unreachable | Firewall or routing configuration |
| Function execution fails | Runtime exception or missing dependency |

Do not assume that the first visible error identifies the root cause.

### 🖆 Troubleshooting Principles

* Establish the actual impact.
* Identify when the issue started.
* Determine which users or services are affected.
* Check recent infrastructure and application changes.
* Verify dependencies.
* Use logs, metrics, and traces together.
* Change one relevant variable at a time.
* Prefer reversible changes.
* Verify recovery after remediation.
* Document the root cause and corrective actions.

# 🗁 Troubleshooting Methodology

### 🖆 Standard Troubleshooting Workflow

```mermaid
flowchart TD
    START[Incident Detected]
    IMPACT[Determine Impact and Scope]
    COLLECT[Collect Logs, Metrics and Events]
    CHANGES[Review Recent Changes]
    HYPOTHESIS[Form a Root Cause Hypothesis]
    TEST[Test the Hypothesis]
    FIX[Apply Corrective Action]
    VERIFY[Verify Service Recovery]
    DOCUMENT[Document Root Cause]
    PREVENT[Implement Preventive Actions]

    START --> IMPACT
    IMPACT --> COLLECT
    COLLECT --> CHANGES
    CHANGES --> HYPOTHESIS
    HYPOTHESIS --> TEST
    TEST -->|Confirmed| FIX
    TEST -->|Not Confirmed| COLLECT
    FIX --> VERIFY
    VERIFY -->|Still Failing| COLLECT
    VERIFY -->|Recovered| DOCUMENT
    DOCUMENT --> PREVENT
```

### 🖆 Step 1: Identify the Problem

Determine:

* Which service is failing?
* What is the exact error?
* When did it begin?
* Is the issue intermittent or continuous?
* Does it affect all users or a subset?
* Is production affected?
* Is there a workaround?

Record the incident start time and relevant timestamps.

### 🖆 Step 2: Determine the Scope

Identify affected resources and dependencies.

For example, if a web application is unavailable, investigate:

* DNS resolution.
* CDN availability.
* Load balancer health.
* Application instances.
* Firewall rules.
* Database availability.
* External API dependencies.

### 🖆 Step 3: Collect Evidence

Useful evidence includes:

* Application logs.
* Operating system logs.
* Cloud audit logs.
* Metrics.
* Distributed traces.
* Health checks.
* Resource configuration.
* Deployment history.
* Provider service-health information.

Preserve timestamps and correlation identifiers to connect related events.

### 🖆 Step 4: Review Recent Changes

Investigate changes made shortly before the incident:

* Application deployments.
* Infrastructure modifications.
* IAM policy updates.
* Firewall changes.
* DNS modifications.
* Database schema changes.
* Runtime upgrades.
* Autoscaling configuration.
* Secret rotation.

A recent change is an important investigative lead, but it must be verified.

### 🖆 Step 5: Form and Test a Hypothesis

Example:

**Problem:** Application requests return HTTP 504.

**Hypothesis:** The load balancer is timing out while waiting for the application backend.

**Investigation:**

1. Check load balancer target health.
2. Inspect backend response times.
3. Review application logs.
4. Check database query latency.
5. Compare timeout configurations.
6. Identify the slow dependency.

Use evidence to confirm or reject the hypothesis.

### 🖆 Step 6: Apply Corrective Action

Choose the smallest safe change that addresses the confirmed cause.

Examples:

* Restore a previous configuration.
* Restart an unhealthy process.
* Increase an exhausted capacity limit.
* Correct an IAM policy.
* Repair a network route.
* Roll back a faulty deployment.
* Restore database connectivity.

### 🖆 Step 7: Verify Recovery

Verify:

* Service health.
* Application availability.
* Error rates.
* Request latency.
* Database connectivity.
* User-facing functionality.
* Monitoring alerts.

A successful infrastructure health check does not necessarily mean the application is fully operational.

# 🗁 Essential Troubleshooting Tools

### 🖆 Operating System Tools

| Tool | Purpose |
|---|---|
| `ping` | Basic IP connectivity testing |
| `traceroute` | Trace network paths |
| `tracepath` | Linux path diagnostics |
| `tracert` | Windows path diagnostics |
| `curl` | HTTP and API testing |
| `wget` | Resource retrieval and connectivity testing |
| `nslookup` | DNS investigation |
| `dig` | Detailed DNS queries |
| `ss` | Socket inspection |
| `ip` | Network interface and route inspection |
| `top` | Process and CPU monitoring |
| `free` | Memory inspection |
| `df` | Filesystem capacity |
| `du` | Directory disk usage |
| `journalctl` | Linux systemd logs |
| `systemctl` | Linux service management |

### 🖆 Basic Network Diagnostics

Check IP configuration:

```bash
ip addr
```

Inspect routing:

```bash
ip route
```

Test connectivity:

```bash
ping -c 4 8.8.8.8
```

Trace a network path:

```bash
traceroute example.com
```

Inspect DNS:

```bash
dig example.com
```

Test an HTTPS endpoint:

```bash
curl -Iv https://example.com
```

Inspect listening sockets:

```bash
sudo ss -tulpn
```

### 🖆 Linux Resource Diagnostics

Check CPU and processes:

```bash
top
```

Check memory:

```bash
free -h
```

Check disk capacity:

```bash
df -h
```

Check directory usage:

```bash
sudo du -sh /var/log/*
```

Inspect system logs:

```bash
sudo journalctl -xe
```

Check service status:

```bash
sudo systemctl status nginx
```

### 🖆 Windows Diagnostics

Inspect network configuration:

```powershell
ipconfig /all
```

Test connectivity:

```powershell
Test-Connection 8.8.8.8 -Count 4
```

Inspect DNS:

```powershell
Resolve-DnsName example.com
```

Inspect network connections:

```powershell
Get-NetTCPConnection
```

Check service status:

```powershell
Get-Service
```

Inspect resource usage:

```powershell
Get-Process | Sort-Object CPU -Descending | Select-Object -First 10
```

# 🗁 Cloud Monitoring During Troubleshooting

### 🖆 Metrics

Metrics provide quantitative measurements of resource and application behavior.

Important metrics include:

* CPU utilization.
* Memory utilization.
* Disk utilization.
* Network throughput.
* Request count.
* Request latency.
* Error rate.
* Database connections.
* Queue depth.
* Function duration.

### 🖆 Logs

Logs provide event-level details about application and infrastructure activity.

Useful log categories:

* Application logs.
* System logs.
* Authentication logs.
* Network logs.
* API gateway logs.
* Database logs.
* Audit logs.
* Security logs.

### 🖆 Distributed Traces

Distributed tracing follows requests across multiple services.

A trace can help identify whether latency originates from:

* API gateway processing.
* Application execution.
* Database queries.
* External service calls.
* Message processing.

### 🖆 Correlating Observability Data

```mermaid
flowchart TD
    INCIDENT[Application Incident]
    METRICS[Metrics]
    LOGS[Logs]
    TRACES[Distributed Traces]
    EVENTS[Audit and Deployment Events]
    ANALYSIS[Correlated Investigation]
    ROOT[Root Cause]

    INCIDENT --> METRICS
    INCIDENT --> LOGS
    INCIDENT --> TRACES
    INCIDENT --> EVENTS

    METRICS --> ANALYSIS
    LOGS --> ANALYSIS
    TRACES --> ANALYSIS
    EVENTS --> ANALYSIS

    ANALYSIS --> ROOT
```

Combining these sources provides a stronger investigation than examining any single source independently.

# 🗁 HTTP and Application Error Diagnosis

### 🖆 Common HTTP Status Codes

| Status | Meaning | Troubleshooting Direction |
|---|---|---|
| 200 | Successful request | Verify response content |
| 301 | Permanent redirect | Inspect redirect configuration |
| 302 | Temporary redirect | Inspect redirect destination |
| 400 | Bad request | Validate request parameters |
| 401 | Unauthorized | Check authentication |
| 403 | Forbidden | Check authorization and policies |
| 404 | Not found | Check route and resource |
| 408 | Request timeout | Investigate request processing |
| 409 | Conflict | Check application state |
| 429 | Too many requests | Check rate limits |
| 500 | Internal server error | Inspect backend logs |
| 502 | Bad gateway | Check upstream service |
| 503 | Service unavailable | Check service health and capacity |
| 504 | Gateway timeout | Investigate backend response latency |

### 🖆 HTTP Troubleshooting Commands

Inspect response headers:

```bash
curl -I https://example.com
```

Inspect detailed request execution:

```bash
curl -v https://example.com
```

Test a POST endpoint:

```bash
curl -X POST https://api.example.com/orders \
  -H "Content-Type: application/json" \
  -d '{"productId":"P100","quantity":2}'
```

Check response time:

```bash
curl -o /dev/null \
  -s \
  -w "HTTP: %{http_code}\nTotal: %{time_total}s\n" \
  https://example.com
```

### 🖆 Application Log Investigation

For a Linux application using systemd:

```bash
sudo journalctl -u application.service \
  --since "30 minutes ago"
```

Follow logs in real time:

```bash
sudo journalctl -u application.service -f
```

Search for errors:

```bash
sudo journalctl -u application.service \
  | grep -i error
```

Use timestamps, request IDs, and trace IDs to connect application errors to infrastructure events.

# 🗁 Incident Management

### 🖆 Incident Severity

A practical severity classification can be:

| Severity | Description |
|---|---|
| SEV-1 | Critical outage or major business impact |
| SEV-2 | Significant service degradation |
| SEV-3 | Limited functionality or partial impact |
| SEV-4 | Minor issue with a workaround |

Severity definitions should align with the organization's incident-management policy.

### 🖆 Incident Response Workflow

```mermaid
flowchart TD
    DETECT[Detect Incident]
    DECLARE[Declare and Classify]
    RESPOND[Assign Incident Owner]
    INVESTIGATE[Investigate]
    MITIGATE[Mitigate Impact]
    RECOVER[Restore Service]
    REVIEW[Post-Incident Review]
    ACTIONS[Track Corrective Actions]

    DETECT --> DECLARE
    DECLARE --> RESPOND
    RESPOND --> INVESTIGATE
    INVESTIGATE --> MITIGATE
    MITIGATE --> RECOVER
    RECOVER --> REVIEW
    REVIEW --> ACTIONS
```

### 🖆 Incident Documentation

Record:

* Incident identifier.
* Date and time.
* Affected services.
* Business impact.
* Detection method.
* Error messages.
* Investigation timeline.
* Root cause.
* Corrective actions.
* Recovery verification.
* Preventive measures.

### 🖆 Root Cause Analysis

A root cause analysis should explain:

1. What happened?
2. When did it happen?
3. Which systems were affected?
4. Why did the failure occur?
5. Why was it not detected earlier?
6. What restored service?
7. What prevents recurrence?

Avoid stopping at superficial explanations such as "the server crashed." Determine the underlying resource, configuration, software, or operational condition.

### 🖆 Five Whys Example

**Incident:** API service became unavailable.

| Why | Finding |
|---|---|
| Why did the API fail? | Backend instances became unhealthy |
| Why did instances become unhealthy? | Memory usage reached critical levels |
| Why did memory usage increase? | A new application version retained large objects |
| Why was the problem not detected earlier? | No memory-growth alert existed |
| Why was the alert missing? | Memory monitoring was not included in deployment acceptance criteria |

The corrective actions should address both the memory issue and the monitoring gap.

# 🗁 Preventive Troubleshooting Practices

### 🖆 Infrastructure Practices

* Use Infrastructure as Code.
* Maintain configuration consistency.
* Monitor capacity and quotas.
* Use automated health checks.
* Maintain backups.
* Test disaster recovery.
* Document network architecture.
* Review IAM policies.
* Monitor provider service health.

### 🖆 Application Practices

* Implement structured logging.
* Use distributed tracing.
* Set appropriate timeouts.
* Handle errors consistently.
* Use health endpoints.
* Apply retry limits.
* Implement idempotency.
* Monitor application dependencies.
* Test failure scenarios.

### 🖆 Operational Practices

* Maintain incident runbooks.
* Define escalation procedures.
* Review alerts regularly.
* Record infrastructure changes.
* Perform post-incident reviews.
* Test recovery procedures.
* Track recurring problems.
* Assign ownership for corrective actions.

# 🗁 Practical Labs

### 🖆 Lab: Diagnose an Unavailable Web Application

Create a test environment with a Linux VM and web server.

Tasks:

* Stop the web service.
* Test the HTTP endpoint.
* Inspect service status.
* Review system logs.
* Identify the failure.
* Restore the service.
* Verify HTTP availability.

Expected tools:

```bash
curl -Iv http://SERVER_IP
sudo systemctl status nginx
sudo journalctl -u nginx -n 100
sudo systemctl restart nginx
```

### 🖆 Lab: Investigate High CPU Usage

Tasks:

* Generate CPU load in a test VM.
* Observe CPU utilization.
* Identify resource-intensive processes.
* Inspect process details.
* Stop the test workload.
* Verify recovery.

Useful commands:

```bash
top
ps aux --sort=-%cpu | head
uptime
```

### 🖆 Lab: Investigate Disk Capacity Problems

Tasks:

* Create test files.
* Observe filesystem usage.
* Identify large directories.
* Inspect log growth.
* Remove only disposable test data.
* Verify recovered disk capacity.

Useful commands:

```bash
df -h
sudo du -sh /var/log/*
sudo find /var/log -type f -size +100M
```

### 🖆 Lab: Troubleshoot DNS Resolution

Tasks:

* Query a valid DNS record.
* Inspect the DNS response.
* Compare recursive resolvers.
* Inspect local resolver configuration.
* Identify an incorrect test DNS record.
* Correct the record.
* Verify resolution.

Useful commands:

```bash
dig example.com
dig @8.8.8.8 example.com
nslookup example.com
```

### 🖆 Lab: Investigate an HTTP 502 Error

Tasks:

* Deploy a reverse proxy and backend application.
* Stop the backend.
* Send a request through the proxy.
* Inspect proxy logs.
* Check backend connectivity.
* Restore the backend.
* Verify successful requests.

### 🖆 Lab: Investigate a Cloud Service Failure

Tasks:

* Deploy a cloud application.
* Introduce a controlled configuration failure.
* Inspect provider monitoring.
* Review application logs.
* Examine resource configuration.
* Restore the original configuration.
* Verify service recovery.

Use a non-production environment and record each change.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is cloud troubleshooting?
2. What is the difference between a symptom and a root cause?
3. Why should the impact and scope be established first?
4. Which tools are useful for diagnosing DNS problems?
5. How can you identify CPU saturation on Linux?
6. How can you inspect available disk capacity?
7. What does HTTP 403 indicate?
8. What is the difference between HTTP 502 and HTTP 504?
9. Why should recent infrastructure changes be investigated?
10. How do logs, metrics, and traces complement each other?
11. What is a root cause analysis?
12. What is the purpose of an incident runbook?
13. Why should recovery be verified after remediation?
14. What is a post-incident review?
15. How can Infrastructure as Code reduce configuration problems?

### 🖆 Practical Assignment

Build a cloud troubleshooting playbook for a production-style web application.

Include:

* Application availability checks.
* Compute diagnostics.
* Storage diagnostics.
* Database connectivity checks.
* DNS investigation.
* Network troubleshooting.
* IAM and authorization investigation.
* Log and metric analysis.
* Incident severity classification.
* Root cause analysis.
* Recovery verification.
* Preventive actions.

For each scenario, document:

* Symptoms.
* Investigation commands.
* Evidence to collect.
* Possible root causes.
* Corrective action.
* Recovery verification.
* Prevention strategy.

# 🗁 Summary

Cloud troubleshooting combines infrastructure knowledge, application diagnostics, observability, networking, security, and incident management.

A disciplined process begins by identifying impact, collecting evidence, reviewing recent changes, testing hypotheses, applying corrective actions, and verifying recovery.

Effective troubleshooting does not end when the service becomes available again. Root cause analysis, documentation, and preventive improvements are essential to building reliable cloud environments.
