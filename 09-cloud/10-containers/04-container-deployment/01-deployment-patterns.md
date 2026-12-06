# Container Deployment Patterns

Container deployment is the process of releasing containerized applications into an environment where they can run and serve users.

A deployment strategy determines how application versions are introduced, how traffic is distributed, how failures are handled, and how previous versions can be restored.

Cloud platforms provide multiple deployment approaches, including:

* Rolling deployments.
* Recreate deployments.
* Blue-green deployments.
* Canary deployments.
* A/B deployments.
* Shadow deployments.
* Immutable deployments.

Choosing an appropriate deployment pattern helps improve application availability, release safety, scalability, and operational reliability.

# 🗁 Learning Objectives

By the end of this document, you should understand:

* Common container deployment patterns.
* How Kubernetes manages application deployments.
* Rolling updates and rollback strategies.
* Blue-green and canary deployment workflows.
* Traffic routing and release control.
* Deployment health checks.
* Container deployment automation.
* How to select an appropriate deployment strategy.

# 🗁 Container Deployment Architecture

A typical container deployment pipeline moves application code through build, registry, deployment, and runtime stages.

```mermaid
flowchart LR
    DEV["Developer"] --> CODE["Source Code"]
    CODE --> CI["CI Pipeline"]
    CI --> BUILD["Build Container Image"]
    BUILD --> SCAN["Image Security Scan"]
    SCAN --> REG["Container Registry"]
    REG --> CD["CD Pipeline"]
    CD --> PLATFORM["Container Platform"]
    PLATFORM --> APP["Running Application"]
    APP --> MON["Monitoring"]
    MON --> FEEDBACK["Release Feedback"]
    FEEDBACK --> DEV
```

The deployment platform may be Kubernetes, Amazon ECS, Azure Container Apps, Google Cloud Run, or another container execution service.

# 🗁 Deployment Strategy Fundamentals

A deployment strategy defines how a new application version replaces or runs alongside an existing version.

Important considerations include:

| Consideration | Description |
|---|---|
| Availability | Whether the application remains accessible during deployment. |
| Release speed | How quickly a new version becomes available. |
| Rollback | How easily the previous version can be restored. |
| Traffic management | How requests are distributed between versions. |
| Resource usage | Additional compute capacity required during deployment. |
| Risk | Potential impact of a faulty release. |
| Compatibility | Whether old and new versions can operate together. |
| Observability | How deployment health and application behavior are evaluated. |

A deployment strategy should match the application's architecture, traffic patterns, reliability requirements, and infrastructure capabilities.

# 🗁 Recreate Deployment

A recreate deployment stops the existing application version before starting the new version.

Workflow:

1. Stop the existing application.
2. Remove or terminate old containers.
3. Start containers using the new image.
4. Verify that the new version is healthy.
5. Resume normal application usage.

```mermaid
flowchart TD
    A["Version 1 Running"] --> B["Stop Version 1"]
    B --> C["Application Temporarily Unavailable"]
    C --> D["Start Version 2"]
    D --> E{"Version 2 Healthy?"}
    E -->|Yes| F["Version 2 Serving Traffic"]
    E -->|No| G["Recovery or Rollback"]
```

**Advantages**

* Simple deployment process.
* No need to run two application versions simultaneously.
* Useful for applications that cannot safely run multiple versions.

**Disadvantages**

* Application downtime during deployment.
* Slower recovery if startup fails.
* Less suitable for availability-sensitive applications.

**Suitable use cases**

* Development environments.
* Internal tools with acceptable downtime.
* Applications requiring exclusive access to a resource during upgrades.

# 🗁 Rolling Deployment

A rolling deployment gradually replaces existing application instances with new instances.

Instead of stopping every old container simultaneously, the platform updates a controlled number of instances at a time.

```mermaid
flowchart TD
    A["Version 1: 4 Replicas"] --> B["Create New Version 2 Replica"]
    B --> C["Verify New Replica"]
    C --> D["Remove One Version 1 Replica"]
    D --> E["Repeat the Update"]
    E --> F["Version 2: 4 Replicas"]
```

**Advantages**

* Can maintain application availability.
* Gradually introduces the new version.
* Uses existing deployment infrastructure.
* Supports controlled rollout and rollback.

**Disadvantages**

* Old and new versions may run simultaneously.
* Requires backward-compatible application behavior.
* Deployment can take longer than replacing all instances at once.
* Incorrect readiness checks can expose unhealthy instances.

**Suitable use cases**

* Stateless web applications.
* REST APIs.
* Microservices.
* Applications that support temporary version coexistence.

# 🗁 Kubernetes Rolling Updates

Kubernetes Deployments support rolling updates through their update strategy.

Example:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
spec:
  replicas: 4
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: web-app
  template:
    metadata:
      labels:
        app: web-app
    spec:
      containers:
        - name: web-app
          image: example/web-app:v2
          ports:
            - containerPort: 8080
          readinessProbe:
            httpGet:
              path: /health
              port: 8080
            initialDelaySeconds: 5
            periodSeconds: 10
```

Important settings:

| Setting | Description |
|---|---|
| `maxSurge` | Maximum additional Pods that can be created during an update. |
| `maxUnavailable` | Maximum Pods that can be unavailable during an update. |
| `replicas` | Desired number of application Pods. |
| `readinessProbe` | Determines whether a Pod can receive traffic. |

Apply the deployment:

```bash
kubectl apply -f deployment.yaml
```

Monitor the rollout:

```bash
kubectl rollout status deployment/web-app
```

Inspect deployment history:

```bash
kubectl rollout history deployment/web-app
```

Undo the latest rollout:

```bash
kubectl rollout undo deployment/web-app
```

A successful Kubernetes rollout does not automatically guarantee application correctness. Application-level tests and monitoring are still required.

# 🗁 Blue-Green Deployment

Blue-green deployment maintains two separate application environments:

* Blue: currently active production version.
* Green: new application version.

The new version is deployed to the inactive environment and tested before production traffic is switched.

```mermaid
flowchart TD
    USERS["Users"] --> ROUTER["Traffic Router"]

    ROUTER --> BLUE["Blue Environment: Version 1"]
    ROUTER -. "Switch Traffic" .-> GREEN["Green Environment: Version 2"]

    GREEN --> TEST["Validation and Testing"]
    TEST --> APPROVE["Release Approval"]
    APPROVE --> SWITCH["Change Traffic Routing"]
    SWITCH --> GREEN
```

Deployment workflow:

1. Run the existing application in the blue environment.
2. Deploy the new version in the green environment.
3. Perform health checks and integration tests.
4. Verify configuration and database compatibility.
5. Switch production traffic to green.
6. Monitor the new version.
7. Keep blue available temporarily for rollback.

**Advantages**

* Fast traffic switching.
* Clear separation between application versions.
* Easier rollback when the previous environment remains available.
* Production validation before switching traffic.

**Disadvantages**

* Requires additional infrastructure capacity.
* Database changes can complicate rollback.
* Environment configuration must remain consistent.
* Traffic switching must be coordinated with sessions and background jobs.

**Suitable use cases**

* Production web applications.
* Customer-facing APIs.
* Applications requiring controlled release cutovers.
* Systems where rapid rollback is important.

# 🗁 Canary Deployment

Canary deployment releases a new application version to a small percentage of users or requests before expanding the rollout.

The new version is monitored while the majority of traffic continues using the stable version.

```mermaid
flowchart TD
    USERS["Incoming Traffic"] --> ROUTER["Traffic Router"]

    ROUTER -->|95%| STABLE["Stable Version"]
    ROUTER -->|5%| CANARY["Canary Version"]

    STABLE --> MON["Metrics and Monitoring"]
    CANARY --> MON

    MON --> DECISION{"Canary Healthy?"}
    DECISION -->|Yes| INCREASE["Increase Canary Traffic"]
    DECISION -->|No| ROLLBACK["Stop Canary and Restore Stable Traffic"]
    INCREASE --> COMPLETE["Complete Release"]
```

Example traffic progression:

| Release Stage | Stable Version | Canary Version |
|---|---:|---:|
| Initial | 100% | 0% |
| First test | 95% | 5% |
| Second test | 90% | 10% |
| Third test | 75% | 25% |
| Final rollout | 0% | 100% |

These percentages are illustrative. Actual traffic allocation depends on the routing platform and release policy.

**Advantages**

* Limits the initial impact of a faulty release.
* Supports production testing with real traffic.
* Enables gradual confidence building.
* Allows metric-based rollout decisions.

**Disadvantages**

* Requires traffic-splitting capabilities.
* Requires reliable monitoring and alerting.
* Adds release-management complexity.
* Some bugs may only appear at higher traffic levels.

**Suitable use cases**

* High-traffic web applications.
* Microservices.
* Customer-facing APIs.
* Applications requiring risk-controlled releases.

# 🗁 A/B Deployment

A/B deployment sends different application versions to different user groups to compare behavior and outcomes.

Unlike a canary deployment, which primarily focuses on reducing release risk, A/B deployment often evaluates product or user-experience changes.

Example:

* Group A receives Version 1.
* Group B receives Version 2.
* Product analytics compare conversion rates, engagement, and other metrics.

```mermaid
flowchart TD
    USERS["Incoming Users"] --> ROUTER["Experiment Router"]
    ROUTER --> A["Group A: Version 1"]
    ROUTER --> B["Group B: Version 2"]
    A --> METRICS["Analytics Platform"]
    B --> METRICS
    METRICS --> RESULT["Compare Experiment Results"]
```

**Advantages**

* Supports product experimentation.
* Enables data-driven decisions.
* Allows controlled comparison of application behavior.

**Disadvantages**

* Requires experiment design and measurement.
* User assignment must remain consistent.
* Results can be affected by external variables.
* Requires careful handling of user data and privacy.

**Suitable use cases**

* UI experiments.
* Feature evaluation.
* Pricing or checkout experiments.
* Product behavior comparisons.

# 🗁 Shadow Deployment

Shadow deployment sends copies of production requests to a new application version without allowing its responses to affect real users.

The stable version remains responsible for serving responses.

The shadow version processes mirrored requests so that its behavior can be evaluated.

```mermaid
flowchart TD
    USERS["Users"] --> ROUTER["Request Router"]
    ROUTER --> STABLE["Stable Version"]
    ROUTER -. "Mirrored Requests" .-> SHADOW["Shadow Version"]
    STABLE --> RESPONSE["Response Returned to User"]
    SHADOW --> LOGS["Comparison and Monitoring"]
    RESPONSE --> USERS
```

**Advantages**

* Tests a new version using realistic traffic.
* Does not expose users to shadow responses.
* Helps identify performance and compatibility issues.

**Disadvantages**

* Requires additional compute resources.
* Can duplicate writes or external side effects.
* Requires careful isolation of databases and downstream services.
* Mirrored requests may contain sensitive information.

**Suitable use cases**

* Major application rewrites.
* API migration.
* Performance testing.
* New runtime or framework evaluation.

Shadow environments should use isolated or controlled downstream dependencies so mirrored requests do not create duplicate transactions or unintended side effects.

# 🗁 Immutable Deployment

Immutable deployment creates a new container image for each release rather than modifying an existing running image.

The deployment references a specific image version or digest.

Example:

```text
example/web-app:v1
example/web-app:v2
```

A stronger content reference uses an image digest:

```text
example/web-app@sha256:IMAGE_DIGEST
```

Workflow:

```mermaid
flowchart TD
    CODE["Application Source"] --> BUILD["Build New Image"]
    BUILD --> SCAN["Scan and Validate"]
    SCAN --> PUSH["Push Immutable Image"]
    PUSH --> DEPLOY["Deploy New Image Reference"]
    DEPLOY --> VERIFY["Verify Application"]
    VERIFY --> RELEASE["Release Completed"]
```

**Advantages**

* Reproducible deployment artifacts.
* Clear release history.
* Easier rollback to known image versions.
* Reduced risk of unexpected image changes.

**Disadvantages**

* Requires image version management.
* Old images consume registry storage.
* Configuration changes still require deployment management.

Immutable deployment is a useful foundation for reliable CI/CD pipelines.

# 🗁 Deployment Strategy Comparison

| Strategy | Downtime Risk | Resource Overhead | Rollback Characteristics |
|---|---|---|---|
| Recreate | Higher | Lower | Requires restarting the previous version |
| Rolling | Usually low | Moderate | Supported through deployment history or previous image |
| Blue-green | Low during cutover | Higher | Fast if the previous environment remains ready |
| Canary | Usually low | Moderate | Stop rollout and redirect traffic |
| A/B | Depends on implementation | Moderate | Change experiment assignment or routing |
| Shadow | Usually low for users | Higher | Stop mirrored traffic |
| Immutable | Depends on rollout method | Depends on strategy | Redeploy a previous immutable artifact |

No strategy guarantees zero downtime. Availability also depends on health checks, application compatibility, infrastructure, database migrations, and traffic routing.

# 🗁 Database Compatibility During Deployment

Application deployment frequently involves database schema changes.

Running old and new application versions simultaneously can create compatibility problems if a database change is not backward compatible.

A safer approach is the expand-and-contract migration pattern.

**Expand phase**

* Add new database columns or tables.
* Keep old fields available.
* Deploy code that supports both old and new structures.

**Migration phase**

* Backfill existing records.
* Validate the migrated data.
* Move application reads and writes to the new structure.

**Contract phase**

* Remove obsolete fields after all old application versions have been retired.

```mermaid
flowchart TD
    A["Existing Database Schema"] --> B["Expand: Add Compatible Schema"]
    B --> C["Deploy Compatible Application"]
    C --> D["Migrate Existing Data"]
    D --> E["Verify New Application Behavior"]
    E --> F["Contract: Remove Obsolete Schema"]
```

This approach reduces the risk of breaking an application during rolling or canary deployments.

# 🗁 Health Checks During Deployment

Health checks help determine whether a newly deployed container is ready to serve traffic.

Important Kubernetes probes include:

| Probe | Purpose |
|---|---|
| Startup Probe | Determines whether the application has completed startup. |
| Readiness Probe | Determines whether the container can receive traffic. |
| Liveness Probe | Determines whether the container should be restarted. |

Example:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: health-check-demo
spec:
  containers:
    - name: web
      image: nginx:stable
      ports:
        - containerPort: 80
      startupProbe:
        httpGet:
          path: /
          port: 80
        periodSeconds: 5
        failureThreshold: 30
      readinessProbe:
        httpGet:
          path: /
          port: 80
        periodSeconds: 5
      livenessProbe:
        httpGet:
          path: /
          port: 80
        periodSeconds: 10
```

Use appropriate endpoints and thresholds for the actual application.

A readiness failure should remove an instance from normal traffic without necessarily restarting it. A liveness failure can cause a restart, so it should detect unrecoverable application states rather than temporary dependency failures.

# 🗁 Traffic Management

Traffic management controls how requests reach application versions.

Common mechanisms include:

* Kubernetes Services.
* Ingress controllers.
* Gateway API implementations.
* Cloud load balancers.
* Service meshes.
* API gateways.
* DNS-based routing.

Example:

```mermaid
flowchart TD
    CLIENT["Client Requests"] --> LB["Cloud Load Balancer"]
    LB --> ROUTER["Traffic Routing Layer"]
    ROUTER --> STABLE["Stable Application"]
    ROUTER --> CANARY["Canary Application"]
    STABLE --> DB["Application Dependencies"]
    CANARY --> DB
```

Traffic routing can use:

* Weighted distribution.
* HTTP headers.
* URL paths.
* Cookies.
* User identity.
* Geographic location.
* Request attributes.

The available routing features depend on the selected platform and networking implementation.

# 🗁 Deployment Patterns on Cloud Platforms

Cloud platforms provide different mechanisms for implementing deployment strategies.

| Platform | Common Deployment Capabilities |
|---|---|
| Amazon ECS | Rolling deployments, deployment circuit breaker, blue-green integrations through supported deployment services. |
| Amazon EKS | Kubernetes Deployments, Services, Ingress, Gateway API implementations, progressive delivery tools. |
| Azure Container Apps | Revisions, traffic splitting, revision labels, managed scaling. |
| Azure AKS | Kubernetes Deployments, Services, Ingress, Gateway API implementations, progressive delivery tools. |
| Google Cloud Run | Revisions, traffic allocation, gradual rollout and rollback. |
| Google GKE | Kubernetes Deployments, Services, Ingress, Gateway API implementations, progressive delivery tools. |

Platform features and deployment integrations vary by service, configuration, and release. Verify current service documentation before implementing a production release process.

# 🗁 AWS ECS Deployment Example

Amazon ECS supports rolling deployments for services using the ECS deployment controller.

A service maintains a desired number of tasks. During deployment, ECS replaces tasks according to the deployment configuration and service health requirements.

A simplified deployment flow:

```mermaid
flowchart TD
    IMAGE["New Image in ECR"] --> TASK["Update Task Definition"]
    TASK --> SERVICE["Update ECS Service"]
    SERVICE --> DEPLOY["ECS Deployment"]
    DEPLOY --> HEALTH["Health Checks"]
    HEALTH --> DECISION{"Healthy?"}
    DECISION -->|Yes| COMPLETE["Deployment Complete"]
    DECISION -->|No| RECOVERY["Rollback or Recovery"]
```

Example command:

```bash
aws ecs update-service \
  --cluster CLUSTER_NAME \
  --service SERVICE_NAME \
  --task-definition TASK_DEFINITION_FAMILY
```

Monitor the service:

```bash
aws ecs describe-services \
  --cluster CLUSTER_NAME \
  --services SERVICE_NAME
```

ECS deployment behavior depends on the deployment controller and service configuration. Blue-green deployment can be implemented through supported integrations such as CodeDeploy.

# 🗁 Azure Container Apps Deployment Example

Azure Container Apps supports application revisions.

A revision represents an immutable snapshot of a Container App version and its configuration.

With multiple active revisions, traffic can be distributed between versions.

Simplified workflow:

```mermaid
flowchart TD
    APP["Azure Container App"] --> R1["Revision 1"]
    APP --> R2["Revision 2"]
    R1 --> T1["Stable Traffic"]
    R2 --> T2["Canary Traffic"]
    T1 --> MON["Monitoring"]
    T2 --> MON
    MON --> DECISION{"Release Healthy?"}
    DECISION -->|Yes| PROMOTE["Promote Revision 2"]
    DECISION -->|No| RESTORE["Restore Previous Traffic Allocation"]
```

Example Azure CLI commands:

```bash
az containerapp revision list \
  --name APP_NAME \
  --resource-group RESOURCE_GROUP
```

Inspect traffic configuration:

```bash
az containerapp show \
  --name APP_NAME \
  --resource-group RESOURCE_GROUP
```

The exact revision and traffic configuration commands depend on the Container Apps environment and CLI version.

# 🗁 Google Cloud Run Deployment Example

Cloud Run creates revisions when a service is updated.

Traffic can be allocated between revisions, allowing controlled releases.

Example deployment:

```bash
gcloud run deploy SERVICE_NAME \
  --image REGION-docker.pkg.dev/PROJECT_ID/REPOSITORY/IMAGE:TAG \
  --region REGION
```

List revisions:

```bash
gcloud run revisions list \
  --service SERVICE_NAME \
  --region REGION
```

Describe a service:

```bash
gcloud run services describe SERVICE_NAME \
  --region REGION
```

Traffic can be configured to direct requests to specific revisions.

Example traffic configuration:

```bash
gcloud run services update-traffic SERVICE_NAME \
  --region REGION \
  --to-revisions REVISION_1=95,REVISION_2=5
```

The revision names must exist in the service. Verify the resulting traffic allocation before considering the rollout complete.

# 🗁 Deployment Automation

A CI/CD pipeline automates the process of building, testing, publishing, and deploying container images.

Typical stages include:

1. Source checkout.
2. Dependency installation.
3. Application testing.
4. Container image build.
5. Image vulnerability scanning.
6. Image publication.
7. Deployment to a test environment.
8. Integration and smoke testing.
9. Production rollout.
10. Post-deployment monitoring.

```mermaid
flowchart TD
    A["Source Commit"] --> B["Build and Unit Tests"]
    B --> C["Build Container Image"]
    C --> D["Security Scan"]
    D --> E["Push to Registry"]
    E --> F["Deploy to Staging"]
    F --> G["Integration Tests"]
    G --> H{"Approved?"}
    H -->|No| I["Stop Release"]
    H -->|Yes| J["Deploy to Production"]
    J --> K["Monitor Release"]
    K --> L{"Healthy?"}
    L -->|Yes| M["Complete"]
    L -->|No| N["Rollback"]
```

Useful automation tools include:

* GitHub Actions.
* GitLab CI/CD.
* Jenkins.
* Azure DevOps.
* Google Cloud Build.
* AWS CodePipeline.
* Argo CD.
* Flux CD.

# 🗁 GitOps Deployment

GitOps uses a Git repository as the declarative source of truth for application and infrastructure configuration.

A GitOps controller continuously reconciles the actual environment with the desired state stored in Git.

```mermaid
flowchart TD
    DEV["Developer"] --> GIT["Git Repository"]
    GIT --> CTRL["GitOps Controller"]
    CTRL --> CLUSTER["Kubernetes Cluster"]
    CLUSTER --> STATE["Actual Application State"]
    STATE --> CTRL
    CTRL --> RECONCILE["Reconciliation"]
    RECONCILE --> CLUSTER
```

Common GitOps tools include:

* Argo CD.
* Flux CD.

Benefits include:

* Version-controlled deployment configuration.
* Auditable change history.
* Consistent environment definitions.
* Automated reconciliation.
* Easier review and rollback of configuration changes.

GitOps does not remove the need for testing, access control, secrets management, or release approval.

# 🗁 Deployment Rollback

Rollback restores a previous application version or deployment configuration when a new release fails.

Common rollback approaches include:

* Kubernetes Deployment rollback.
* Redeploying a previous container image.
* Reverting a GitOps commit.
* Switching blue-green traffic back to the previous environment.
* Restoring a previous canary traffic allocation.
* Reverting a Cloud Run revision allocation.

Kubernetes example:

```bash
kubectl rollout history deployment/web-app
```

View a specific revision:

```bash
kubectl rollout history deployment/web-app --revision=2
```

Rollback:

```bash
kubectl rollout undo deployment/web-app
```

Check status:

```bash
kubectl rollout status deployment/web-app
```

A rollback may not reverse database migrations, external side effects, or data changes. Database compatibility and recovery procedures must be designed separately.

# 🗁 Deployment Observability

Deployment observability helps teams determine whether a release improves or degrades application behavior.

Important metrics include:

| Metric | Purpose |
|---|---|
| Error Rate | Measures failed requests. |
| Latency | Measures response time. |
| Throughput | Measures request volume. |
| CPU Usage | Shows processor consumption. |
| Memory Usage | Shows memory consumption. |
| Restart Count | Identifies unstable containers. |
| Availability | Measures service accessibility. |
| Saturation | Indicates resource pressure. |

A deployment should be evaluated using both infrastructure metrics and application-level service indicators.

Example release decision:

```mermaid
flowchart TD
    START["New Version Deployed"] --> CHECK["Collect Release Metrics"]
    CHECK --> ERR{"Error Rate Within Limit?"}
    ERR -->|No| ROLLBACK["Rollback"]
    ERR -->|Yes| LAT{"Latency Within Limit?"}
    LAT -->|No| ROLLBACK
    LAT -->|Yes| HEALTH{"Health Checks Passing?"}
    HEALTH -->|No| ROLLBACK
    HEALTH -->|Yes| PROMOTE["Continue Rollout"]
```

Thresholds should be based on the application's service-level objectives and normal operating behavior.

# 🗁 Deployment Security

Secure container deployments throughout the release lifecycle.

Recommended practices:

* Use trusted and maintained base images.
* Scan images before release.
* Pin image digests where reproducibility is required.
* Sign images and verify signatures where supported.
* Generate and retain software bills of materials.
* Avoid embedding secrets in images.
* Use short-lived deployment credentials where possible.
* Restrict production deployment permissions.
* Separate build and deployment identities.
* Protect CI/CD secrets.
* Apply admission policies where supported.
* Record deployment events and audit logs.

A secure image alone does not guarantee a secure deployment. Runtime permissions, network access, configuration, and application behavior also matter.

# 🗁 Selecting a Deployment Strategy

Use the following decision guide:

| Requirement | Suitable Strategy |
|---|---|
| Simple release with acceptable downtime | Recreate |
| Gradual replacement of application instances | Rolling |
| Fast environment-level traffic switching | Blue-green |
| Gradual production exposure | Canary |
| Product experiment comparison | A/B |
| Test new version with mirrored traffic | Shadow |
| Reproducible release artifacts | Immutable |

Consider these questions before selecting a pattern:

* Can old and new application versions run together?
* Is temporary downtime acceptable?
* Can the platform split traffic?
* Is extra infrastructure capacity available?
* Are database migrations backward compatible?
* Can the team monitor application health?
* How quickly must rollback happen?
* Does the release require approval or experimentation?

# 🗁 Common Deployment Mistakes

**Deploying unverified images**

Deploying images without testing or scanning can introduce defects and vulnerabilities.

**Using mutable production tags**

A tag such as `latest` can point to different image contents over time. Prefer controlled versioning and image digests.

**Ignoring readiness checks**

A container may be running but not ready to serve traffic.

**Deploying incompatible database changes**

Old application versions may fail when the database schema changes unexpectedly.

**Insufficient capacity during rolling updates**

Additional Pods may require more CPU and memory than the cluster can provide.

**No rollback plan**

A deployment process without a tested recovery procedure can increase outage duration.

**Monitoring only infrastructure metrics**

Low CPU usage does not guarantee that an application is returning correct responses.

**Exposing canary users to uncontrolled behavior**

Canary releases need deliberate traffic allocation, monitoring, and rollback conditions.

# 🗁 Practical Lab: Kubernetes Rolling Deployment

**Objective**

Deploy an application, update its container image, monitor the rollout, and practice rollback.

**Step 1: Create the initial Deployment**

```bash
kubectl create deployment demo-app \
  --image=nginx:stable
```

**Step 2: Scale the application**

```bash
kubectl scale deployment demo-app --replicas=4
```

**Step 3: Verify running Pods**

```bash
kubectl get deployments
kubectl get pods
```

**Step 4: Update the image**

```bash
kubectl set image deployment/demo-app \
  nginx=nginx:alpine
```

**Step 5: Monitor the rollout**

```bash
kubectl rollout status deployment/demo-app
```

**Step 6: Inspect rollout history**

```bash
kubectl rollout history deployment/demo-app
```

**Step 7: Roll back**

```bash
kubectl rollout undo deployment/demo-app
```

**Step 8: Verify the restored version**

```bash
kubectl describe deployment demo-app
kubectl get pods
```

**Step 9: Clean up**

```bash
kubectl delete deployment demo-app
```

# 🗁 Knowledge Check

1. What is a container deployment strategy?
2. How does a recreate deployment work?
3. What is the main advantage of a rolling deployment?
4. What are `maxSurge` and `maxUnavailable`?
5. How does blue-green deployment support rollback?
6. What is the purpose of canary deployment?
7. How does A/B deployment differ from canary deployment?
8. What is shadow deployment?
9. Why are immutable container images useful?
10. What is the expand-and-contract database migration pattern?
11. What is the difference between readiness and liveness probes?
12. How does GitOps manage application deployments?
13. Which metrics should be monitored after a release?
14. Why is a rollback plan not sufficient to reverse every database change?

# 🗁 Summary

Container deployment patterns define how new application versions are released and how production traffic moves between versions.

The major strategies include recreate, rolling, blue-green, canary, A/B, shadow, and immutable deployment.

Reliable deployments require more than updating a container image. They also depend on:

* Application health checks.
* Traffic management.
* Backward-compatible database changes.
* Deployment automation.
* Observability.
* Security controls.
* Rollback and recovery procedures.

Selecting the right deployment pattern helps teams release applications safely while balancing availability, cost, complexity, and release speed.
