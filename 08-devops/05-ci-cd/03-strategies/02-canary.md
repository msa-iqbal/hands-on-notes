# Canary Deployment

Canary deployment is a release strategy that gradually introduces a new application version to a small subset of production users before making it available to everyone.

The new version, called the **canary release**, runs alongside the stable version. Traffic is gradually shifted toward the canary while monitoring application health, performance, and user behavior.

If the canary performs successfully, its traffic percentage increases until it handles all production traffic. If problems occur, traffic can be redirected to the stable version.

Canary deployment reduces the risk of releasing defective software to the entire user base.

# 🗁 Understanding Canary Deployment

### 🖆 What Is Canary Deployment?

Canary deployment introduces a new release to a limited portion of production traffic.

For example:

```text
Initial:
Stable Version: 100%
Canary Version:   0%

Stage 1:
Stable Version:  90%
Canary Version:  10%

Stage 2:
Stable Version:  75%
Canary Version:  25%

Stage 3:
Stable Version:  50%
Canary Version:  50%

Final:
Stable Version:   0%
Canary Version: 100%
```

The traffic percentages are illustrative. Actual rollout increments depend on application risk, traffic volume, monitoring confidence, and business requirements.

### 🖆 Why Use Canary Deployment?

A new release may pass automated tests but still behave differently under real production traffic.

Canary deployment helps detect:

* Production-only application defects.
* Unexpected latency increases.
* Memory or CPU consumption problems.
* Database performance regressions.
* API compatibility issues.
* Integration failures.
* User experience problems.
* Business transaction failures.

Only a subset of users is initially exposed to the new version, limiting the potential impact of a defective release.

### 🖆 Canary Deployment Architecture

```mermaid
flowchart TD
    U["Production Users"] --> R["Traffic Router"]
    R --> S["Stable Version"]
    R --> C["Canary Version"]
    S --> M["Monitoring"]
    C --> M
    M --> D{"Canary Healthy?"}
    D -->|Yes| P["Increase Canary Traffic"]
    D -->|No| B["Return Traffic to Stable"]
```

# 🗁 Canary Deployment Lifecycle

### 🖆 Deploy the Stable Version

The existing application version handles all production traffic.

```text
Stable: 100%
Canary:   0%
```

### 🖆 Deploy the Canary Version

Deploy the new version alongside the stable version.

The canary should have its own identifiable deployment, workload, or release version.

```text
Stable: 100%
Canary:   0%
```

At this stage, the new version can be tested without exposing it to ordinary production traffic.

### 🖆 Route a Small Percentage of Traffic

Send a limited percentage of production requests to the canary.

Example:

```text
Stable: 95%
Canary:  5%
```

This initial exposure allows the team to observe real-world behavior with limited risk.

### 🖆 Monitor Canary Performance

Compare the canary against the stable version.

Important signals include:

* Request success rate.
* HTTP 5xx error rate.
* Response latency.
* CPU and memory utilization.
* Database query performance.
* Application exceptions.
* Business transaction success rate.

### 🖆 Increase Traffic Gradually

If the canary satisfies the defined health criteria, increase its traffic allocation.

Example:

```text
5% → 10% → 25% → 50% → 75% → 100%
```

Each stage should include an appropriate observation period and automated or manual validation.

### 🖆 Complete or Abort the Release

If all stages succeed, the canary becomes the stable production version.

If the canary fails, remove its production traffic and restore the stable version to full traffic.

# 🗁 Canary Deployment Workflow

```mermaid
flowchart TD
    A["Build New Release"] --> B["Run CI Tests"]
    B --> C["Deploy Canary"]
    C --> D["Route Small Traffic Percentage"]
    D --> E["Monitor Metrics"]
    E --> F{"Health Criteria Met?"}
    F -->|No| G["Stop Canary Rollout"]
    G --> H["Return Traffic to Stable"]
    F -->|Yes| I{"More Rollout Stages?"}
    I -->|Yes| J["Increase Canary Traffic"]
    J --> E
    I -->|No| K["Promote Canary"]
    K --> L["Complete Deployment"]
```

# 🗁 Traffic Distribution Strategies

Traffic distribution determines which users or requests reach the canary.

### 🖆 Percentage-Based Routing

The traffic router distributes requests according to configured percentages.

Example:

```text
Stable: 90%
Canary: 10%
```

This is one of the most common canary deployment approaches.

Advantages:

* Simple rollout model.
* Easy to understand.
* Supports gradual traffic increases.
* Suitable for large applications.

Considerations:

* Requires a traffic management layer.
* Request distribution may vary over short periods.
* Low traffic volumes may produce insufficient observations.

### 🖆 Header-Based Routing

Requests containing a specific HTTP header are directed to the canary.

Example:

```http
GET /api/products HTTP/1.1
Host: example.com
X-Canary: true
```

The router can send matching requests to the canary while sending ordinary requests to the stable version.

Useful for:

* Internal testing.
* QA verification.
* Selected beta users.
* Feature validation.
* Controlled release testing.

### 🖆 Cookie-Based Routing

A routing system can use cookies to assign users to a particular version.

Example:

```http
Set-Cookie: release=canary; Path=/; Secure; HttpOnly
```

A user assigned to the canary can continue using that version across multiple requests.

This helps maintain a consistent experience.

### 🖆 User-Based Routing

Users can be assigned to a release group using a stable identifier.

Example:

```text
User Group A → Stable
User Group B → Canary
Internal Users → Canary
```

This is useful when a business wants to expose new releases to selected users first.

### 🖆 Geographic Routing

Traffic can be distributed by geographic region.

Example:

```text
Region A → Stable
Region B → Canary
Region C → Stable
```

This approach is useful for regional applications, but differences in regional infrastructure and user behavior must be considered when interpreting results.

# 🗁 Canary Analysis

Canary analysis evaluates whether the new release is healthy enough to receive additional production traffic.

### 🖆 Key Performance Indicators

| Metric | What It Measures |
|---|---|
| Error rate | Percentage of failed requests |
| Request latency | Time required to process requests |
| Throughput | Requests processed per unit of time |
| CPU utilization | Processor consumption |
| Memory utilization | Application memory consumption |
| Availability | Ability to serve successful requests |
| Business success rate | Successful business operations |

### 🖆 Error Rate

Error rate measures the percentage of failed requests.

\[
\text{Error Rate}
=

\frac{\text{Failed Requests}}{\text{Total Requests}}
\times 100
\]

Example:

```text
Total Requests: 10,000
Failed Requests: 100

Error Rate = 1%
```

The canary error rate should be compared with the stable version.

### 🖆 Request Latency

Latency measures the time required to complete a request.

Common latency percentiles include:

* P50: Median response time.
* P90: 90% of requests complete within this time.
* P95: 95% of requests complete within this time.
* P99: 99% of requests complete within this time.

Comparing latency percentiles can reveal performance regressions that averages may hide.

### 🖆 Throughput

Throughput measures how many requests an application handles during a period.

A canary with increasing error rates under production load may indicate a capacity or performance problem.

### 🖆 Business Metrics

Technical metrics alone do not establish that a release is successful.

Business metrics may include:

* Completed purchases.
* Successful payments.
* User registrations.
* Successful file uploads.
* Completed workflows.
* API transaction success.

A release can have healthy infrastructure metrics while breaking an important business operation.

# 🗁 Canary Analysis Example

Suppose a stable application and a canary version receive production traffic.

| Metric | Stable | Canary |
|---|---:|---:|
| Request count | 90,000 | 10,000 |
| Failed requests | 90 | 30 |
| Error rate | 0.1% | 0.3% |
| P95 latency | 180 ms | 240 ms |
| CPU utilization | 45% | 52% |

The canary has a higher error rate and latency than the stable version.

A deployment system might pause the rollout and investigate before increasing traffic.

### 🖆 Automated Analysis Conditions

Example release criteria:

```text
Error rate:
Canary <= 0.2%

P95 latency:
Canary <= 250 ms

CPU utilization:
Canary <= 75%

Availability:
Canary >= 99.9%
```

These values are illustrative thresholds, not universal production standards.

A reliable analysis should compare canary behavior with stable behavior, account for traffic volume, and use an appropriate observation window.

# 🗁 Canary Deployment with Kubernetes

Kubernetes can run stable and canary Deployments simultaneously.

A standard Kubernetes Service does not provide native percentage-based traffic splitting. A traffic management component, such as an ingress controller or service mesh, is needed for weighted routing.

### 🖆 Stable Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-stable
spec:
  replicas: 9
  selector:
    matchLabels:
      app: my-app
      version: stable
  template:
    metadata:
      labels:
        app: my-app
        version: stable
    spec:
      containers:
        - name: app
          image: my-app:1.0.0
          ports:
            - containerPort: 3000
```

### 🖆 Canary Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-canary
spec:
  replicas: 1
  selector:
    matchLabels:
      app: my-app
      version: canary
  template:
    metadata:
      labels:
        app: my-app
        version: canary
    spec:
      containers:
        - name: app
          image: my-app:1.1.0
          ports:
            - containerPort: 3000
```

The replica ratio is not a strict traffic percentage. Kubernetes Service endpoint selection does not guarantee weighted distribution based on replica count.

### 🖆 Stable Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: app-stable
spec:
  selector:
    app: my-app
    version: stable
  ports:
    - port: 80
      targetPort: 3000
```

### 🖆 Canary Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: app-canary
spec:
  selector:
    app: my-app
    version: canary
  ports:
    - port: 80
      targetPort: 3000
```

These Services provide separate endpoints for the stable and canary workloads.

### 🖆 Inspect Deployments

```bash
kubectl get deployments
kubectl get pods --show-labels
kubectl get services
```

### 🖆 Scale the Canary

```bash
kubectl scale deployment app-canary --replicas=2
```

Scaling changes the number of canary instances, not a guaranteed percentage of incoming traffic.

### 🖆 Roll Back the Canary

Remove the canary workload:

```bash
kubectl delete deployment app-canary
```

The stable Deployment remains available.

In production, traffic routing should be configured to stop sending requests to the canary before or as the canary workload is removed.

# 🗁 Canary Deployment with Nginx

Nginx can distribute requests between stable and canary upstreams using weighted load balancing.

### 🖆 Upstream Configuration

```nginx
upstream application {
    server stable-app:3000 weight=90;
    server canary-app:3000 weight=10;
}

server {
    listen 80;

    location / {
        proxy_pass http://application;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

The weights define the relative distribution of requests among available upstream servers.

In this example:

```text
Stable Weight: 90
Canary Weight: 10

Approximate Distribution:
Stable: 90%
Canary: 10%
```

Actual distribution can vary because of request volume, connection behavior, server availability, and routing configuration.

### 🖆 Increase Canary Traffic

Change the weights:

```nginx
upstream application {
    server stable-app:3000 weight=75;
    server canary-app:3000 weight=25;
}
```

### 🖆 Promote Canary

Route all traffic to the canary:

```nginx
upstream application {
    server canary-app:3000;
}
```

Validate and reload:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

### 🖆 Roll Back Canary

Restore the stable upstream:

```nginx
upstream application {
    server stable-app:3000;
}
```

Then reload Nginx:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

For production use, configuration updates should be automated and validated, and the stable upstream should remain healthy throughout the rollout.

# 🗁 Canary Deployment with a Service Mesh

A service mesh provides traffic management between application services.

Examples include:

* Istio.
* Linkerd.
* Consul service mesh.

Service meshes can support advanced release controls, including weighted traffic distribution, request routing, telemetry, and policy enforcement.

### 🖆 Istio Traffic Splitting

A simplified Istio configuration can distribute traffic between stable and canary services.

```yaml
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: my-app
spec:
  hosts:
    - my-app
  http:
    - route:
        - destination:
            host: my-app-stable
          weight: 90
        - destination:
            host: my-app-canary
          weight: 10
```

The configuration sends approximately 90% of matching traffic to the stable destination and 10% to the canary destination.

### 🖆 Increase Canary Traffic

Update the weights:

```yaml
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: my-app
spec:
  hosts:
    - my-app
  http:
    - route:
        - destination:
            host: my-app-stable
          weight: 50
        - destination:
            host: my-app-canary
          weight: 50
```

### 🖆 Promote Canary

```yaml
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: my-app
spec:
  hosts:
    - my-app
  http:
    - route:
        - destination:
            host: my-app-canary
          weight: 100
```

### 🖆 Roll Back Traffic

Set the stable destination to 100% and the canary destination to 0%.

```yaml
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: my-app
spec:
  hosts:
    - my-app
  http:
    - route:
        - destination:
            host: my-app-stable
          weight: 100
        - destination:
            host: my-app-canary
          weight: 0
```

# 🗁 Canary Deployment with CI/CD

Canary deployment can be automated using CI/CD pipelines.

### 🖆 Typical Pipeline Stages

```mermaid
flowchart TD
    A["Source Checkout"] --> B["Build Artifact"]
    B --> C["Run Automated Tests"]
    C --> D["Publish Artifact"]
    D --> E["Deploy Canary"]
    E --> F["Run Smoke Tests"]
    F --> G["Start Canary Analysis"]
    G --> H{"Metrics Acceptable?"}
    H -->|No| I["Stop Rollout and Roll Back"]
    H -->|Yes| J{"More Traffic Stages?"}
    J -->|Yes| K["Increase Traffic"]
    K --> G
    J -->|No| L["Promote Canary"]
    L --> M["Complete Release"]
```

### 🖆 Example GitHub Actions Workflow

```yaml
name: Canary Deployment

on:
  workflow_dispatch:

jobs:
  deploy-canary:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Build application
        run: docker build -t my-app:${{ github.sha }} .

      - name: Deploy canary
        run: |
          ./deploy-canary.sh "${{ github.sha }}"

      - name: Run smoke tests
        run: |
          ./smoke-test.sh canary

      - name: Route 10 percent traffic
        run: |
          ./set-traffic.sh stable 90 canary 10

      - name: Analyze canary
        run: |
          ./analyze-canary.sh
```

This example shows the initial canary stage. A complete pipeline must implement artifact publishing, secure deployment access, metric collection, analysis thresholds, subsequent traffic stages, and promotion or rollback logic.

### 🖆 Progressive Traffic Stages

A pipeline can use several rollout stages:

```text
Stage 1:  5% Canary
Stage 2: 10% Canary
Stage 3: 25% Canary
Stage 4: 50% Canary
Stage 5: 75% Canary
Stage 6: 100% Canary
```

Each stage should proceed only after the configured validation criteria are satisfied.

# 🗁 Canary Rollback

Rollback stops the canary release and redirects traffic to the stable version.

### 🖆 Rollback Triggers

A canary rollout should be stopped when:

* Error rates exceed acceptable limits.
* P95 or P99 latency increases significantly.
* Critical application endpoints fail.
* Database errors increase.
* Resource utilization becomes abnormal.
* Business transactions fail.
* Monitoring detects a severe security or reliability issue.

### 🖆 Rollback Workflow

```mermaid
flowchart TD
    A["Canary Receives Traffic"] --> B["Analyze Metrics"]
    B --> C{"Failure Detected?"}
    C -->|No| D["Continue Rollout"]
    C -->|Yes| E["Set Canary Traffic to Zero"]
    E --> F["Route Traffic to Stable"]
    F --> G["Verify Stable Health"]
    G --> H["Investigate Canary Failure"]
```

### 🖆 Important Rollback Considerations

Redirecting traffic does not automatically reverse:

* Database modifications.
* External API operations.
* Messages already published.
* Files written to shared storage.
* Transactions completed by canary requests.
* Changes to shared infrastructure.

Applications should use backward-compatible migrations, idempotent operations, and independent recovery procedures for shared dependencies.

# 🗁 Canary vs Blue-Green Deployment

Both strategies deploy a new version alongside an existing version, but they control production traffic differently.

| Feature | Canary | Blue-Green |
|---|---|---|
| Traffic exposure | Gradual | Usually switched between environments |
| Initial new-version traffic | Small percentage | Typically zero before switching |
| Validation | Under limited production traffic | Before full traffic switching |
| Rollback | Reduce canary traffic to zero | Switch traffic to previous environment |
| Resource requirements | Depends on canary capacity | Usually requires two full environments |
| Release control | Fine-grained | Environment-based |
| Risk exposure | Gradually increases | Changes significantly at switch |

### 🖆 When to Use Canary

Choose canary deployment when:

* The application has substantial production traffic.
* Gradual user exposure is important.
* Reliable monitoring is available.
* Performance and business metrics can be compared.
* The team needs controlled experimentation.

### 🖆 When to Use Blue-Green

Choose blue-green deployment when:

* Fast environment switching is important.
* Two production-like environments can be maintained.
* Pre-release validation is preferred.
* Immediate traffic rollback is required.
* Infrastructure cost is acceptable.

The strategies can also be combined. For example, a new release can be deployed into a separate Green environment and then introduced gradually using canary traffic routing.

# 🗁 Canary Deployment Challenges

### 🖆 Low Traffic Volume

A small application may not receive enough requests to produce statistically meaningful observations.

A canary may appear healthy simply because too few users have exercised the affected functionality.

### 🖆 Traffic Imbalance

Stable and canary versions may receive different types of requests.

For example, the canary might receive more expensive operations, making its performance appear worse.

Traffic distribution and metric comparison should account for request characteristics.

### 🖆 Stateful Applications

Applications that maintain local state can behave inconsistently when users move between versions.

Shared sessions, external state storage, and compatible data formats help reduce this problem.

### 🖆 Database Compatibility

Both versions may interact with the same database.

Schema changes should support old and new versions during the rollout and rollback window.

### 🖆 Background Processing

Canary instances may consume messages or execute scheduled jobs alongside stable instances.

Duplicate processing, inconsistent behavior, and conflicting side effects must be controlled.

### 🖆 Monitoring Quality

Unreliable or incomplete metrics can cause incorrect rollout decisions.

Monitoring should cover both infrastructure health and business functionality.

### 🖆 Long Observation Windows

Some defects appear only after sustained traffic, scheduled operations, or specific user behavior.

The rollout should include sufficient observation time for the application's workload.

# 🗁 Canary Deployment Best Practices

### 🖆 Start with Limited Exposure

Begin with a small traffic percentage and increase it gradually.

### 🖆 Define Success Criteria

Establish measurable thresholds before deployment begins.

### 🖆 Compare Stable and Canary

Evaluate both versions using equivalent metrics and representative traffic.

### 🖆 Automate Rollback

Ensure critical failures can stop the rollout and restore stable traffic quickly.

### 🖆 Use Production-Like Testing

Validate the canary against realistic dependencies and configurations.

### 🖆 Maintain Release Observability

Use metrics, logs, traces, and business indicators.

### 🖆 Preserve User Consistency

Use stable routing assignments when users need to remain on the same version.

### 🖆 Protect Shared Dependencies

Design database migrations and background processing for simultaneous application versions.

### 🖆 Record Rollout Decisions

Record traffic percentages, analysis results, approvals, and rollback events.

### 🖆 Test the Entire Recovery Process

Verify that traffic can be redirected and that the stable version remains functional.

# 🗁 Practical Exercises

### 🖆 Exercise: Nginx Canary Deployment

1. Deploy stable version `1.0.0`.
2. Deploy canary version `1.1.0`.
3. Configure Nginx weighted upstreams.
4. Route 90% of traffic to stable.
5. Route 10% of traffic to canary.
6. Test both application versions.
7. Increase canary traffic to 25%.
8. Monitor application behavior.
9. Promote the canary to 100%.
10. Practice rollback to stable.

### 🖆 Exercise: Kubernetes Canary Deployment

1. Create a stable Deployment.
2. Create a canary Deployment.
3. Configure separate Services.
4. Install or configure a traffic management component.
5. Route a small percentage of traffic to canary.
6. Inspect Pod and application health.
7. Increase traffic gradually.
8. Remove canary traffic if validation fails.
9. Verify that stable remains healthy.

### 🖆 Exercise: Automated Canary Analysis

1. Configure application metrics.
2. Collect request count and error rate.
3. Measure P95 latency.
4. Define acceptable thresholds.
5. Deploy a canary release.
6. Compare canary metrics with stable metrics.
7. Pause the rollout when thresholds fail.
8. Trigger rollback.
9. Record the deployment result.

### 🖆 Exercise: GitHub Actions Integration

1. Create a GitHub Actions deployment workflow.
2. Build and publish a versioned artifact.
3. Deploy the artifact as a canary.
4. Run smoke tests.
5. Configure traffic weights.
6. Execute metric analysis.
7. Increase traffic when validation passes.
8. Implement rollback when validation fails.
9. Promote the canary after successful validation.

# 🗁 Key Takeaways

* Canary deployment introduces a new version to a limited portion of production traffic.
* Traffic gradually increases when the canary satisfies health criteria.
* Failed canaries can be removed from production traffic without replacing the stable version.
* Percentage-based, header-based, cookie-based, and user-based routing support different release requirements.
* Error rate, latency, throughput, resource usage, and business metrics are important canary indicators.
* Kubernetes needs an appropriate traffic management component for weighted routing.
* Nginx and service meshes can implement traffic splitting.
* CI/CD pipelines can automate deployment, analysis, promotion, and rollback.
* Shared databases, sessions, background workers, and external dependencies require compatibility planning.
* Reliable monitoring and tested rollback procedures are essential for safe canary releases.
