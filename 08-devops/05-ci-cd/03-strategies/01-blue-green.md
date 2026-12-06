# Blue-Green Deployment

Blue-green deployment is a release strategy that maintains two separate production environments: Blue and Green.

One environment serves live production traffic while the other hosts the new application version. Once the new version is deployed and verified, traffic is switched from the current environment to the new one.

This approach reduces deployment risk, supports rapid rollback, and helps achieve minimal downtime.

# 🗁 Understanding Blue-Green Deployment

### 🖆 What Is Blue-Green Deployment?

Blue-green deployment uses two production-like environments:

* **Blue:** The currently active production environment.
* **Green:** The environment containing the new application release.

Only one environment normally receives production traffic at a time.

Example:

```text
Before Deployment:

Users
  |
  v
Load Balancer
  |
  v
Blue Environment
Version 1.0.0

Green Environment
Standby
```

After deploying the new version:

```text
Users
  |
  v
Load Balancer
  |
  v
Blue Environment
Version 1.0.0

Green Environment
Version 1.1.0
```

After successful validation:

```text
Users
  |
  v
Load Balancer
  |
  v
Green Environment
Version 1.1.0

Blue Environment
Version 1.0.0
Standby
```

### 🖆 Why Use Blue-Green Deployment?

Traditional deployment methods may update a running application directly. If the deployment fails, users can experience downtime or inconsistent behavior.

Blue-green deployment separates the release process from production traffic switching.

Benefits include:

* Reduced deployment downtime.
* Fast rollback through traffic switching.
* Production-like testing before release.
* Clear separation between application versions.
* Controlled release activation.
* Easier validation of new releases.

### 🖆 Blue-Green Architecture

```mermaid
flowchart TD
    U["Users"] --> LB["Load Balancer / Traffic Router"]
    LB --> B["Blue Environment"]
    LB --> G["Green Environment"]
    B --> DB[("Shared Database")]
    G --> DB
    B --> O["Observability"]
    G --> O
```

The two environments may use separate application infrastructure while sharing selected external services, such as a database, cache, or message broker.

Shared dependencies require compatibility planning.

# 🗁 Blue-Green Deployment Lifecycle

### 🖆 Initial State

Blue serves production traffic.

Green is inactive or prepared for the next release.

```text
Blue  → Production Traffic
Green → Standby
```

### 🖆 Deploy New Version

Deploy the new application version to Green without changing production traffic.

```text
Blue  → Production Traffic → Version 1.0.0
Green → Version 1.1.0
```

### 🖆 Validate Green Environment

Run validation checks against Green:

* Application health checks.
* API endpoint tests.
* Integration tests.
* Database connectivity checks.
* Security checks.
* Performance checks.
* Smoke tests.

Green should be ready to serve production traffic before switching.

### 🖆 Switch Traffic

Update the load balancer, reverse proxy, ingress, or traffic router to direct users to Green.

```text
Before:
Users → Blue

After:
Users → Green
```

### 🖆 Monitor New Release

Monitor the new environment after traffic switching.

Important signals include:

* HTTP error rates.
* Request latency.
* CPU and memory utilization.
* Application logs.
* Database performance.
* Business transaction failures.

### 🖆 Keep Previous Environment Available

Keep Blue available for a defined rollback period.

If Green fails, redirect traffic to Blue.

Once Green is stable and the rollback window has passed, Blue can be prepared for the next release.

# 🗁 Blue-Green Deployment Workflow

```mermaid
flowchart TD
    A["Start Release"] --> B["Blue Serves Production"]
    B --> C["Deploy New Version to Green"]
    C --> D["Run Automated Tests"]
    D --> E{"Tests Passed?"}
    E -->|No| F["Fix Green Environment"]
    F --> C
    E -->|Yes| G["Run Smoke and Health Checks"]
    G --> H{"Healthy?"}
    H -->|No| F
    H -->|Yes| I["Switch Production Traffic to Green"]
    I --> J["Monitor Production"]
    J --> K{"Stable?"}
    K -->|Yes| L["Complete Release"]
    K -->|No| M["Switch Traffic Back to Blue"]
    M --> N["Investigate Failure"]
```

# 🗁 Traffic Switching

Traffic switching determines which environment receives production requests.

The switching mechanism depends on the deployment architecture.

### 🖆 Load Balancer Switching

A load balancer can route requests to either environment.

Example:

```text
Production Load Balancer
        |
        v
Active Target Group
        |
        +---- Blue
        |
        +---- Green
```

The active target group is changed after Green passes validation.

Advantages:

* Centralized traffic management.
* Fast switching.
* Health-based target selection.
* Suitable for multiple application instances.

### 🖆 Nginx Switching

Nginx can route traffic to different upstream application environments.

Example directory structure:

```text
deployment/
├── nginx/
│   ├── blue.conf
│   ├── green.conf
│   └── active.conf
├── blue/
└── green/
```

Blue upstream configuration:

```nginx
upstream application {
    server blue-app:3000;
}

server {
    listen 80;

    location / {
        proxy_pass http://application;
    }
}
```

Green upstream configuration:

```nginx
upstream application {
    server green-app:3000;
}

server {
    listen 80;

    location / {
        proxy_pass http://application;
    }
}
```

To switch environments, activate the appropriate configuration and validate it:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

Nginx reloads its configuration without requiring a full service restart.

### 🖆 DNS Switching

DNS can direct a domain to different environment endpoints.

Example:

```text
Before:
app.example.com → Blue IP

After:
app.example.com → Green IP
```

DNS-based switching is possible but may not be instantaneous because of DNS caching and TTL behavior.

It is generally less suitable when immediate rollback is required.

### 🖆 Kubernetes Service Switching

Kubernetes Services can route traffic to Pods using label selectors.

Blue Deployment:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-blue
spec:
  replicas: 3
  selector:
    matchLabels:
      app: my-app
      version: blue
  template:
    metadata:
      labels:
        app: my-app
        version: blue
    spec:
      containers:
        - name: app
          image: my-app:1.0.0
          ports:
            - containerPort: 3000
```

Green Deployment:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-green
spec:
  replicas: 3
  selector:
    matchLabels:
      app: my-app
      version: green
  template:
    metadata:
      labels:
        app: my-app
        version: green
    spec:
      containers:
        - name: app
          image: my-app:1.1.0
          ports:
            - containerPort: 3000
```

Production Service initially targets Blue:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-app
spec:
  selector:
    app: my-app
    version: blue
  ports:
    - port: 80
      targetPort: 3000
```

Switch production traffic to Green:

```bash
kubectl patch service my-app \
  -p '{"spec":{"selector":{"version":"green"}}}'
```

Verify the selected endpoints:

```bash
kubectl get endpoints my-app
kubectl get pods --show-labels
```

Rollback to Blue:

```bash
kubectl patch service my-app \
  -p '{"spec":{"selector":{"version":"blue"}}}'
```

This example uses a Kubernetes Service selector to switch traffic. Production implementations should also configure readiness probes, resource requests and limits, security settings, and appropriate network policies.

# 🗁 Blue-Green with Docker Compose

Docker Compose can run separate application environments on the same host or across multiple hosts.

### 🖆 Compose Configuration

```yaml
services:
  blue:
    image: my-app:1.0.0
    container_name: app-blue
    expose:
      - "3000"

  green:
    image: my-app:1.1.0
    container_name: app-green
    expose:
      - "3000"

  nginx:
    image: nginx:alpine
    container_name: app-proxy
    ports:
      - "80:80"
    volumes:
      - ./nginx:/etc/nginx/conf.d:ro
```

### 🖆 Nginx Configuration for Blue

```nginx
upstream application {
    server blue:3000;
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

To activate Green, update the upstream:

```nginx
upstream application {
    server green:3000;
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

Validate and reload Nginx:

```bash
docker compose exec nginx nginx -t
docker compose exec nginx nginx -s reload
```

### 🖆 Test Both Environments

Test Blue directly:

```bash
docker compose exec nginx \
  wget -qO- http://blue:3000/health
```

Test Green directly:

```bash
docker compose exec nginx \
  wget -qO- http://green:3000/health
```

The example assumes both application services expose a `/health` endpoint and share a Docker network.

# 🗁 Database Compatibility

Database compatibility is one of the most important considerations in blue-green deployment.

Even when two application environments are isolated, they may use the same database.

### 🖆 Shared Database Challenge

Consider:

```text
Blue Application → Database
Green Application → Database
```

Blue may use the old schema while Green expects a new schema.

If the database is changed incompatibly, Blue may stop working even though it is still available for rollback.

### 🖆 Expand-and-Contract Migration

Use backward-compatible database changes.

**Expand**

Add new columns, tables, or indexes without immediately removing existing structures.

**Migrate**

Populate new structures and keep old and new representations compatible.

**Switch**

Deploy Green and direct production traffic to it.

**Contract**

Remove obsolete structures only after the previous application version is no longer required.

### 🖆 Database Deployment Example

Suppose an application changes a column:

```text
Old:
users.full_name

New:
users.display_name
```

A safer migration sequence is:

1. Add `display_name` without removing `full_name`.
2. Update the application to support both columns.
3. Backfill existing records.
4. Deploy Green.
5. Verify the new application.
6. Switch production traffic.
7. Wait until rollback is no longer needed.
8. Remove the obsolete column in a later release.

This approach helps keep both environments compatible during the transition.

# 🗁 Blue-Green Deployment in CI/CD

Blue-green deployment can be automated using CI/CD pipelines.

### 🖆 Typical Pipeline Stages

```mermaid
flowchart TD
    A["Source Checkout"] --> B["Build Artifact"]
    B --> C["Run Tests"]
    C --> D["Publish Artifact"]
    D --> E["Deploy to Green"]
    E --> F["Validate Green"]
    F --> G{"Validation Passed?"}
    G -->|No| H["Stop Release"]
    G -->|Yes| I["Approval or Release Gate"]
    I --> J["Switch Production Traffic"]
    J --> K["Monitor"]
    K --> L{"Stable?"}
    L -->|Yes| M["Complete Deployment"]
    L -->|No| N["Switch Back to Blue"]
```

### 🖆 Example GitHub Actions Workflow

```yaml
name: Blue Green Deployment

on:
  workflow_dispatch:

jobs:
  deploy-green:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Build application
        run: docker build -t my-app:${{ github.sha }} .

      - name: Deploy Green
        run: |
          ./deploy-green.sh "${{ github.sha }}"

      - name: Validate Green
        run: |
          ./health-check.sh green

  switch-traffic:
    needs: deploy-green
    runs-on: ubuntu-latest
    environment: production

    steps:
      - name: Switch traffic to Green
        run: |
          ./switch-traffic.sh green

      - name: Verify production
        run: |
          ./health-check.sh production
```

This is a workflow structure rather than a complete executable deployment configuration. The scripts, image publishing, registry authentication, deployment credentials, and production verification must be implemented for the target infrastructure.

### 🖆 Approval Gates

Production traffic switching can require manual approval.

Approval is useful when:

* The application handles critical business operations.
* Production changes require authorization.
* Compliance requires release approval.
* Automated tests cannot validate every business scenario.

GitHub Actions environments can enforce deployment protection rules when configured.

# 🗁 Rollback with Blue-Green Deployment

Blue-green deployment supports rollback by changing the active traffic destination.

### 🖆 Rollback Process

1. Detect a failure in Green.
2. Stop or isolate the defective release.
3. Switch production traffic to Blue.
4. Verify application health.
5. Inspect logs and metrics.
6. Investigate the root cause.
7. Fix and redeploy Green.

### 🖆 Rollback Diagram

```mermaid
flowchart TD
    A["Green Receives Production Traffic"] --> B["Monitor Application"]
    B --> C{"Critical Failure?"}
    C -->|No| D["Continue Monitoring"]
    C -->|Yes| E["Switch Traffic to Blue"]
    E --> F["Verify Blue Health"]
    F --> G{"Recovery Successful?"}
    G -->|Yes| H["Record Incident"]
    G -->|No| I["Escalate Recovery"]
```

### 🖆 Rollback Limitations

Traffic switching does not reverse changes to:

* Database records.
* External APIs.
* Message queues.
* File storage.
* User sessions.
* Shared infrastructure.
* Third-party services.

These dependencies require independent recovery strategies.

# 🗁 Blue-Green Deployment Challenges

### 🖆 Infrastructure Cost

Maintaining two production-like environments can increase infrastructure costs.

Both environments may require:

* Compute resources.
* Networking.
* Storage.
* Monitoring.
* Application dependencies.

### 🖆 Data Consistency

Shared databases and external services must support both application versions during the transition.

### 🖆 Session Management

Users may be routed to a different application environment after switching.

Applications should use compatible session handling, such as:

* Shared session storage.
* Stateless authentication.
* External identity providers.
* Compatible session formats.

### 🖆 Background Workers

Running both environments simultaneously can cause duplicate background jobs or message processing.

Use controlled worker activation, distributed locks, idempotent processing, or separate queues where appropriate.

### 🖆 Long-Lived Connections

WebSockets, streaming connections, and long-running requests may remain connected to the old environment.

Graceful connection draining helps prevent interrupted user sessions.

### 🖆 External Dependencies

Both environments may interact with the same external systems.

Ensure that new application behavior does not create incompatible requests or duplicate side effects.

# 🗁 Blue-Green Best Practices

### 🖆 Maintain Environment Parity

Keep Blue and Green as consistent as possible in infrastructure, runtime, networking, and configuration.

### 🖆 Use Immutable Artifacts

Deploy the same tested artifact that passed the CI pipeline.

### 🖆 Validate Before Switching

Run automated health checks, smoke tests, and integration tests against Green.

### 🖆 Automate Traffic Switching

Use repeatable configuration changes rather than manual edits whenever possible.

### 🖆 Keep Rollback Available

Do not destroy Blue immediately after switching to Green.

### 🖆 Monitor After Release

Observe application metrics, logs, traces, and business transactions after traffic switching.

### 🖆 Plan Database Migrations

Use backward-compatible migrations to preserve the ability to run either version.

### 🖆 Define the Rollback Window

Determine how long the previous environment remains available and what conditions permit its removal.

### 🖆 Test Recovery Procedures

Periodically test traffic switching and rollback in a controlled environment.

# 🗁 Practical Exercises

### 🖆 Exercise: Local Blue-Green Deployment

1. Create two application versions.
2. Run both versions on separate ports.
3. Configure Nginx as a reverse proxy.
4. Route traffic to Blue.
5. Deploy the new version to Green.
6. Test Green independently.
7. Switch traffic to Green.
8. Verify the application.
9. Switch back to Blue.

### 🖆 Exercise: Kubernetes Blue-Green Deployment

1. Create Blue and Green Deployments.
2. Configure separate version labels.
3. Create a Kubernetes Service.
4. Route traffic to Blue.
5. Deploy the new image to Green.
6. Verify Green Pod readiness.
7. Change the Service selector.
8. Test production traffic.
9. Restore Blue using the previous selector.

### 🖆 Exercise: CI/CD Automation

1. Create a CI/CD workflow.
2. Build and publish an immutable artifact.
3. Deploy the artifact to Green.
4. Run health checks.
5. Add a production approval gate.
6. Switch traffic.
7. Monitor the new release.
8. Implement automatic rollback on critical failure.

### 🖆 Exercise: Database Compatibility

1. Create an initial database schema.
2. Deploy the Blue application.
3. Add a backward-compatible schema change.
4. Deploy Green.
5. Verify both versions against the database.
6. Switch production traffic.
7. Simulate a rollback.
8. Confirm that Blue still works.
9. Document when obsolete schema elements can safely be removed.

# 🗁 Key Takeaways

* Blue-green deployment maintains two production-like environments.
* Blue serves the current release while Green receives the new release.
* Traffic switches only after the new environment passes validation.
* Rollback can be performed by redirecting traffic to the previous environment.
* Load balancers, Nginx, DNS, and Kubernetes Services can implement traffic switching.
* Shared databases require backward-compatible schema changes.
* Sessions, background workers, and external dependencies need careful planning.
* Maintaining two environments increases infrastructure cost.
* CI/CD pipelines can automate deployment, validation, approval, and traffic switching.
* The previous environment should remain available until the rollback window closes.
