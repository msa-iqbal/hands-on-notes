# Blue-Green Deployment Strategy

Blue-green deployment is a deployment strategy that maintains two separate production environments:

* **Blue environment:** The currently active production environment.
* **Green environment:** The environment prepared for the new application version.

At any given time, one environment receives production traffic while the other can be prepared, tested, or kept available for rollback.

When the new version is ready, traffic is switched from the active environment to the new environment.

This approach reduces deployment downtime and makes application rollback faster because the previous environment can remain available.

# 🗁 How Blue-Green Deployment Works

### 🖆 Deployment Lifecycle

A typical blue-green deployment follows these steps:

1. Deploy the current application version to the blue environment.
2. Keep blue serving production traffic.
3. Deploy the new version to the green environment.
4. Configure the green environment.
5. Run health checks and smoke tests against green.
6. Switch production traffic from blue to green.
7. Monitor the new production environment.
8. Keep blue available for a defined rollback period.
9. Retire or reuse blue when it is no longer needed.

### 🖆 Blue-Green Architecture

```mermaid id="v5nq0p"
flowchart TD
    U[Users] --> LB[Load Balancer]
    LB -->|Production Traffic| B[Blue Environment]
    LB -.->|Inactive| G[Green Environment]

    B --> DB[(Shared Database)]
    G --> DB

    G --> T[Health Checks and Testing]
    T --> S{Ready for Release?}
    S -->|Yes| SW[Switch Traffic]
    S -->|No| F[Fix or Redeploy]
    SW --> LB
```

The load balancer or routing layer controls which environment receives production traffic.

### 🖆 Before Deployment

Blue is active and green is inactive.

```text id="p9df0x"
                 Users
                   |
             Load Balancer
                   |
              BLUE ACTIVE
                   |
          +--------+--------+
          |                 |
       App v1.0          App v1.0


              GREEN IDLE
                   |
          +--------+--------+
          |                 |
       Available        Available
       Environment      Resources
```

### 🖆 During Deployment

The new version is deployed to green while blue continues serving users.

```text id="z0m7qd"
                 Users
                   |
             Load Balancer
                   |
              BLUE ACTIVE
                   |
                App v1.0


              GREEN TESTING
                   |
                App v2.0
                   |
            Health Verification
```

### 🖆 After Traffic Switching

Green becomes the active production environment.

```text id="kqj3zc"
                 Users
                   |
             Load Balancer
                   |
             GREEN ACTIVE
                   |
                App v2.0


              BLUE STANDBY
                   |
                App v1.0
                   |
              Rollback Ready
```

# 🗁 Blue-Green Environment Architecture

### 🖆 Infrastructure Separation

Blue and green should have sufficiently isolated application infrastructure.

Each environment may include:

* Application servers.
* Containers.
* Kubernetes workloads.
* Reverse proxies.
* Runtime dependencies.
* Environment-specific configuration.
* Monitoring and logging agents.

Example:

```text id="8cb13f"
Production Infrastructure
|
+-- Blue Environment
|   |
|   +-- Application Servers
|   +-- Application Containers
|   +-- Runtime Configuration
|   +-- Monitoring Agents
|
+-- Green Environment
    |
    +-- Application Servers
    +-- Application Containers
    +-- Runtime Configuration
    +-- Monitoring Agents
```

Both environments should be configured consistently, except for intentional release-specific differences.

### 🖆 Traffic Switching

Traffic switching determines which environment receives production requests.

Common switching mechanisms include:

* Load balancer backend changes.
* Reverse proxy configuration updates.
* DNS changes.
* Kubernetes Service selector changes.
* Cloud traffic routing.
* Service mesh routing.

The switching mechanism should support a controlled and verifiable transition.

### 🖆 Shared and Separate Resources

Blue-green deployments can use either shared or separate resources.

**Shared resources:**

* Database.
* Object storage.
* Message queues.
* External APIs.
* Centralized logging.

**Separate resources:**

* Application instances.
* Deployment artifacts.
* Runtime processes.
* Environment-specific configuration.
* Temporary testing infrastructure.

Shared resources simplify infrastructure management but introduce compatibility and coordination requirements.

# 🗁 Implementing Blue-Green Deployment with Nginx

Nginx can act as a reverse proxy and route production traffic to either blue or green.

### 🖆 Application Environments

Assume:

* Blue application runs on port `3001`.
* Green application runs on port `3002`.

Blue configuration:

```nginx
server {
    listen 3001;

    location / {
        proxy_pass http://127.0.0.1:3000;
    }
}
```

Green configuration:

```nginx
server {
    listen 3002;

    location / {
        proxy_pass http://127.0.0.1:4000;
    }
}
```

These are illustrative application proxy configurations. In a real deployment, each environment should have its own application processes and appropriate upstream definitions.

### 🖆 Nginx Traffic Configuration

Initially, route traffic to blue:

```nginx
upstream application {
    server 127.0.0.1:3001;
}

server {
    listen 80;

    server_name example.com;

    location / {
        proxy_pass http://application;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

To activate green, update the upstream:

```nginx
upstream application {
    server 127.0.0.1:3002;
}
```

Validate the configuration:

```bash
sudo nginx -t
```

Reload Nginx:

```bash
sudo systemctl reload nginx
```

### 🖆 Verify the Active Environment

Check the application response:

```bash
curl -I http://example.com
```

A useful practice is to expose a non-sensitive release identifier through a version endpoint.

For example:

```bash
curl https://example.com/version
```

Expected response:

```json
{
  "version": "2.0.0",
  "environment": "green"
}
```

Avoid exposing internal infrastructure details through public endpoints.

# 🗁 Implementing Blue-Green Deployment with Docker

Docker containers can provide separate application environments.

### 🖆 Docker Compose Configuration

Example `compose.blue.yaml`:

```yaml
services:
  app:
    image: my-app:1.0.0
    container_name: app-blue
    ports:
      - "3001:3000"
    restart: unless-stopped
```

Example `compose.green.yaml`:

```yaml
services:
  app:
    image: my-app:2.0.0
    container_name: app-green
    ports:
      - "3002:3000"
    restart: unless-stopped
```

Start blue:

```bash
docker compose -f compose.blue.yaml up -d
```

Start green:

```bash
docker compose -f compose.green.yaml up -d
```

Verify both environments:

```bash
docker ps
```

Test green directly:

```bash
curl http://localhost:3002/health
```

Once green is verified, change the reverse proxy or load balancer configuration to route production traffic to green.

### 🖆 Rollback with Docker

If green has a critical problem, change the traffic route back to blue.

For example, restore the blue upstream configuration in Nginx and reload it:

```bash
sudo nginx -t

sudo systemctl reload nginx
```

Blue must remain operational and compatible with shared resources for this rollback to work safely.

# 🗁 Blue-Green Deployment with Kubernetes

Kubernetes Services can route traffic to different application versions using label selectors.

### 🖆 Blue Deployment

Example `blue-deployment.yaml`:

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

### 🖆 Green Deployment

Example `green-deployment.yaml`:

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
          image: my-app:2.0.0
          ports:
            - containerPort: 3000
```

### 🖆 Kubernetes Service

Initially, route traffic to blue:

```yaml
apiVersion: v1
kind: Service

metadata:
  name: my-app-service

spec:
  type: ClusterIP

  selector:
    app: my-app
    version: blue

  ports:
    - port: 80
      targetPort: 3000
```

### 🖆 Deploy Both Environments

Apply blue:

```bash
kubectl apply -f blue-deployment.yaml
```

Apply green:

```bash
kubectl apply -f green-deployment.yaml
```

Check both deployments:

```bash
kubectl get deployments

kubectl get pods --show-labels
```

Verify green readiness:

```bash
kubectl rollout status deployment/app-green
```

### 🖆 Switch Traffic to Green

Update the Service selector:

```bash
kubectl patch service my-app-service \
  -p '{"spec":{"selector":{"app":"my-app","version":"green"}}}'
```

Verify the Service:

```bash
kubectl describe service my-app-service
```

Inspect endpoints:

```bash
kubectl get endpoints my-app-service
```

On newer Kubernetes versions, EndpointSlices can also be inspected:

```bash
kubectl get endpointslices \
  -l kubernetes.io/service-name=my-app-service
```

### 🖆 Roll Back to Blue

If green fails, restore the Service selector:

```bash
kubectl patch service my-app-service \
  -p '{"spec":{"selector":{"app":"my-app","version":"blue"}}}'
```

Verify that traffic is routed to blue.

This approach changes the Kubernetes Service selector. It does not automatically validate application compatibility or reverse database changes.

# 🗁 Database Management in Blue-Green Deployment

Database management is one of the most important challenges in blue-green deployment.

Both environments may access the same production database.

During the transition:

```text id="5o5x7s"
          BLUE v1.0
              |
              |
         Shared Database
              |
              |
          GREEN v2.0
```

Both application versions must be compatible with the database schema while they coexist.

### 🖆 Schema Compatibility

Suppose version `1.0.0` uses a column named `username`.

Version `2.0.0` introduces a new column named `display_name`.

A safer migration is:

**Step 1: Expand the schema**

```sql
ALTER TABLE users
ADD COLUMN display_name VARCHAR(150);
```

**Step 2: Deploy compatible application code**

Update the application to support the new column while preserving compatibility with the old representation.

**Step 3: Migrate existing data**

```sql
UPDATE users
SET display_name = username
WHERE display_name IS NULL;
```

**Step 4: Validate the new version**

Verify that green reads and writes data correctly.

**Step 5: Contract the schema**

Only after the old version is retired and no longer depends on the old column should it be removed.

```sql
ALTER TABLE users
DROP COLUMN username;
```

The contract step should occur after the rollback window because removing the old column can make the previous application version incompatible.

### 🖆 Shared Database Risks

Important considerations include:

* Schema compatibility.
* Concurrent writes.
* Session compatibility.
* Cache consistency.
* Background job execution.
* Message queue compatibility.
* Data ownership.
* Long-running transactions.

Switching traffic does not automatically switch database state. Both environments may have already interacted with shared production data.

# 🗁 Advantages of Blue-Green Deployment

### 🖆 Reduced Downtime

The new environment is prepared before production traffic is switched.

This avoids the complete shutdown period associated with a recreate deployment.

### 🖆 Fast Application Rollback

The previous environment can remain available after the traffic switch.

If the new release fails, traffic can be redirected to the previous environment.

### 🖆 Production-Like Testing

The inactive environment can be tested before receiving production traffic.

Testing can include:

* Health checks.
* Smoke tests.
* API validation.
* Integration tests.
* Performance checks.

### 🖆 Clear Environment Separation

The old and new application versions run in separate environments.

This makes release preparation and environment comparison easier.

### 🖆 Controlled Traffic Switching

The traffic routing layer determines which environment receives production requests.

This creates a clear release activation point.

# 🗁 Disadvantages of Blue-Green Deployment

### 🖆 Higher Infrastructure Costs

Two application environments may need to operate simultaneously.

This can increase:

* Compute costs.
* Memory requirements.
* Storage consumption.
* Network capacity requirements.

### 🖆 Database Compatibility Challenges

Both application versions may access the same database.

Incompatible schema changes can make rollback unsafe.

### 🖆 Stateful Application Complexity

Applications that store local sessions, temporary files, or in-memory state need additional planning.

Shared or externalized state may be necessary.

### 🖆 Traffic Switching Risks

A routing configuration mistake can direct users to an unhealthy environment.

Traffic switching must be validated.

### 🖆 Background Processing Risks

Running background workers in both environments may cause duplicate job execution.

Use leader election, distributed locks, idempotent processing, or carefully controlled worker activation where appropriate.

# 🗁 Blue-Green Deployment Best Practices

### 🖆 Keep Environments Consistent

Maintain consistent infrastructure, runtime versions, network policies, and configuration between blue and green.

Differences should be intentional and documented.

### 🖆 Validate Green Before Switching Traffic

Run health checks, smoke tests, and critical workflow tests against green before activation.

### 🖆 Use Automated Traffic Switching

Automate the routing update where possible, but ensure that the process validates the new target before switching.

### 🖆 Keep Blue Available During the Rollback Window

Do not immediately destroy the previous environment after switching traffic.

Keep it available until the new release is sufficiently verified.

### 🖆 Plan Database Changes Separately

Use backward-compatible migrations and expand-and-contract techniques.

### 🖆 Handle Sessions and State

Avoid relying on environment-local state when users may move between environments.

Consider:

* Shared session storage.
* Externalized cache.
* Shared object storage.
* Compatible session formats.

### 🖆 Control Background Workers

Ensure that both environments do not unintentionally process the same jobs simultaneously.

### 🖆 Monitor After Switching

Monitor:

* Request success rate.
* HTTP error rate.
* Application latency.
* Database errors.
* Background job failures.
* CPU and memory usage.
* Health-check status.

### 🖆 Define a Rollback Decision

Set measurable conditions for returning traffic to blue.

Do not rely only on whether the application process is running.

# 🗁 Blue-Green vs Rolling Deployment

| Characteristic | Blue-Green | Rolling |
|---|---|---|
| Environment model | Two separate environments | One environment updated in batches |
| Traffic switching | Usually explicit | Gradual through instance replacement |
| Old and new versions coexist | Yes | Yes |
| Resource requirements | Usually higher | Depends on surge and batch settings |
| Rollback | Often a traffic switch | Usually requires another rollout |
| Testing before activation | Separate environment | Usually limited to individual new instances |
| Complexity | Higher | Moderate |
| Downtime | Usually minimal | Usually minimal |

Blue-green is useful when a separate environment and fast traffic switch are valuable.

Rolling deployment is useful when gradual replacement is preferred and infrastructure resources are more constrained.

# 🗁 Practical Exercises

### 🖆 Exercise: Blue-Green Deployment with Nginx

1. Create two versions of a web application.
2. Run version `1.0.0` on port `3001`.
3. Run version `2.0.0` on port `3002`.
4. Configure Nginx to route traffic to blue.
5. Verify the blue application.
6. Test green directly.
7. Change the Nginx upstream to green.
8. Reload Nginx.
9. Verify production traffic reaches green.
10. Switch back to blue to practice rollback.

### 🖆 Exercise: Blue-Green Deployment with Docker

1. Create blue and green Docker Compose configurations.
2. Start the blue application.
3. Configure a reverse proxy.
4. Deploy the green application.
5. Verify green health.
6. Switch reverse proxy traffic.
7. Monitor application responses.
8. Perform rollback.
9. Document deployment results.

### 🖆 Exercise: Blue-Green Deployment with Kubernetes

1. Create a Kubernetes cluster.
2. Deploy `app-blue`.
3. Deploy `app-green`.
4. Create a Service selecting blue Pods.
5. Verify blue application availability.
6. Test green Pods.
7. Update the Service selector to green.
8. Verify traffic routing.
9. Switch back to blue.
10. Document the rollback process.

# 🗁 Key Takeaways

* Blue-green deployment uses two separate application environments.
* Blue represents the current production environment.
* Green represents the environment prepared for the new release.
* Production traffic switches between the two environments.
* The inactive environment can be tested before activation.
* Keeping the previous environment available enables fast traffic-based rollback.
* Blue-green deployment usually requires additional infrastructure capacity.
* Shared database compatibility is a major consideration.
* Session state and background jobs require careful management.
* Kubernetes Services, Nginx, and cloud load balancers can implement traffic switching.
* Blue-green deployment is useful when minimizing downtime and simplifying application rollback are important.
