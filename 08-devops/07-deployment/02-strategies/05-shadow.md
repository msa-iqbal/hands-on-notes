# Shadow Deployment Strategy

Shadow deployment is a deployment strategy in which a new application version receives copies of real production traffic while the existing stable version continues serving actual user requests.

The new version, called the **shadow version**, processes the copied requests but its responses are not returned to users.

This allows teams to evaluate a new release using realistic production traffic without exposing users to its behavior.

Shadow deployment is particularly useful for testing application changes, performance characteristics, compatibility, and potential regressions before enabling the new version for production traffic.

# 🗁 How Shadow Deployment Works

### 🖆 Deployment Lifecycle

A typical shadow deployment follows these steps:

1. Keep the existing application version serving production traffic.
2. Deploy the new application version in a separate environment.
3. Capture or duplicate selected production requests.
4. Forward the original requests to the stable application.
5. Forward copies of those requests to the shadow application.
6. Allow the stable application to return responses to users.
7. Discard or isolate responses from the shadow application.
8. Compare results, performance, errors, and resource usage.
9. Decide whether the new version is ready for a canary or production rollout.

### 🖆 Shadow Deployment Diagram

```mermaid id="f2w9qs"
flowchart TD
    U[Users] --> P[Traffic Proxy]
    P -->|Original Request| S[Stable Application]
    P -.->|Copied Request| H[Shadow Application]
    S --> R[Response to User]
    H --> D[Discard Shadow Response]
    S --> M[Monitoring]
    H --> M
    M --> A[Compare Results]
    A --> E{Ready for Promotion?}
    E -->|Yes| C[Canary or Production Deployment]
    E -->|No| F[Investigate and Improve]
```

The stable application remains responsible for serving users. The shadow application operates as an additional processing target.

### 🖆 Before Shadow Deployment

Only the stable application receives production traffic.

```text id="1n3v8p"
             Users
               |
          Traffic Proxy
               |
               v
         Stable v1.0.0
               |
          User Response
```

### 🖆 During Shadow Deployment

Production requests are duplicated.

```text id="u8s4fd"
              Users
                |
           Traffic Proxy
                |
         +------+------+
         |             |
         v             v
     Stable v1.0    Shadow v2.0
         |             |
         v             v
    User Response   Discard Response
         |             |
         +------+------+
                |
            Monitoring
```

### 🖆 After Shadow Deployment

After evaluating the new version, the team decides whether to promote it.

```text id="6x7t4j"
        Shadow Testing
              |
        Result Analysis
              |
        +-----+-----+
        |           |
     Successful   Failed
        |           |
        v           v
   Canary or     Fix and
   Production    Retest
```

# 🗁 Shadow Deployment Architecture

### 🖆 Main Components

A shadow deployment commonly includes the following components.

**Stable application**

The existing production application that serves real user requests.

**Shadow application**

The new application version that processes duplicated requests.

**Traffic proxy**

Captures and duplicates requests for both application versions.

**Response isolation**

Prevents shadow responses from being returned to production users.

**Monitoring system**

Collects performance metrics, errors, logs, and application behavior.

**Comparison system**

Analyzes differences between stable and shadow responses.

### 🖆 Architecture Overview

```text id="4f2x9m"
                       Users
                         |
                         v
                    API Gateway
                         |
                   Request Capture
                         |
              +----------+----------+
              |                     |
              v                     v
        Stable Application    Shadow Application
              |                     |
              v                     v
        Production DB         Isolated Resources
              |                     |
              v                     v
        User Response          Test Results
              |                     |
              +----------+----------+
                         |
                     Monitoring
                         |
                   Result Analysis
```

The shadow application should be isolated from production side effects. In particular, copied requests should not cause unintended duplicate payments, emails, notifications, or data modifications.

# 🗁 Request Mirroring

Request mirroring is the process of copying incoming requests and forwarding them to another application without changing the original request flow.

### 🖆 Request Duplication

Suppose a user sends:

```http
POST /api/orders HTTP/1.1
Host: example.com
Content-Type: application/json

{
  "product_id": 101,
  "quantity": 2
}
```

The proxy forwards the original request to the stable application and a copy to the shadow application.

The stable application processes the order and returns the response to the user.

The shadow application processes its copy, but its response is not exposed to the user.

### 🖆 Important Request Properties

When mirroring requests, consider:

* HTTP method.
* Request headers.
* Request body.
* Authentication context.
* Request identifiers.
* Trace identifiers.
* Request timeout.
* Payload size.
* Privacy-sensitive fields.

The shadow environment should receive only the data necessary for the intended test.

### 🖆 Response Isolation

Shadow responses must not interfere with the original production response.

For example:

```text id="0q5g1b"
Stable Response:
HTTP 201 Created

Shadow Response:
HTTP 500 Internal Server Error

User Receives:
HTTP 201 Created
```

The stable application response is returned to the user. The shadow failure is recorded for analysis.

# 🗁 Shadow Deployment with Nginx

Nginx supports request mirroring through the `mirror` directive.

This can be used to duplicate production requests to a shadow application.

### 🖆 Basic Configuration

Assume:

* Stable application runs on port `3001`.
* Shadow application runs on port `3002`.

Example:

```nginx id="s8fx7z"
server {
    listen 80;

    server_name example.com;

    location / {
        mirror /shadow;

        proxy_pass http://127.0.0.1:3001;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Request-ID $request_id;
    }

    location = /shadow {
        internal;

        proxy_pass http://127.0.0.1:3002$request_uri;

        proxy_pass_request_body on;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Request-ID $request_id;
        proxy_set_header Content-Length $content_length;
    }
}
```

### 🖆 Understanding the Configuration

**mirror**

```nginx
mirror /shadow;
```

Creates a mirror subrequest for the original request.

**proxy_pass**

```nginx
proxy_pass http://127.0.0.1:3001;
```

Forwards the original request to the stable application.

**internal**

```nginx
internal;
```

Prevents clients from directly requesting the internal shadow location.

**Shadow proxy**

```nginx
proxy_pass http://127.0.0.1:3002$request_uri;
```

Forwards the mirrored request to the shadow application.

Nginx does not use the shadow response as the user's response.

### 🖆 Disable Request Body Mirroring

For requests where the body should not be duplicated:

```nginx
location / {
    mirror /shadow;
    mirror_request_body off;

    proxy_pass http://127.0.0.1:3001;
}
```

This may be useful for selected testing scenarios, but the shadow application must be designed to handle requests without their original bodies.

### 🖆 Validate and Reload Nginx

Test the configuration:

```bash
sudo nginx -t
```

Reload Nginx:

```bash
sudo systemctl reload nginx
```

### 🖆 Verify Shadow Requests

Inspect stable application logs:

```bash
docker logs stable-app
```

Inspect shadow application logs:

```bash
docker logs shadow-app
```

Send a test request:

```bash
curl -X POST http://localhost/api/orders \
  -H "Content-Type: application/json" \
  -d '{"product_id":101,"quantity":2}'
```

Verify that:

* The stable application receives the request.
* The shadow application receives a copy.
* The user receives only the stable response.
* Shadow processing does not create unintended external side effects.

# 🗁 Shadow Deployment with Service Mesh

A service mesh can support traffic mirroring between application versions.

Istio provides request mirroring through its VirtualService configuration.

### 🖆 Stable and Shadow Deployments

Assume two Kubernetes Deployments:

```text
app-stable
    |
    +-- my-app:1.0.0

app-shadow
    |
    +-- my-app:2.0.0
```

Both versions are deployed separately.

### 🖆 Istio VirtualService Configuration

Example:

```yaml id="az4v3m"
apiVersion: networking.istio.io/v1
kind: VirtualService

metadata:
  name: my-app

spec:
  hosts:
    - my-app.example.com

  http:
    - route:
        - destination:
            host: my-app
            subset: stable
          weight: 100

      mirror:
        host: my-app
        subset: shadow

      mirrorPercentage:
        value: 100
```

The corresponding DestinationRule defines the subsets:

```yaml id="g6pkb1"
apiVersion: networking.istio.io/v1
kind: DestinationRule

metadata:
  name: my-app

spec:
  host: my-app

  subsets:
    - name: stable
      labels:
        version: stable

    - name: shadow
      labels:
        version: shadow
```

The shadow subset must correspond to actual Kubernetes workloads with matching labels.

### 🖆 Apply the Configuration

```bash id="a5p9fz"
kubectl apply -f destination-rule.yaml

kubectl apply -f virtual-service.yaml
```

Inspect resources:

```bash id="7g5w4n"
kubectl get virtualservices

kubectl get destinationrules
```

### 🖆 Verify Request Mirroring

Inspect the stable application's logs:

```bash
kubectl logs deployment/app-stable
```

Inspect the shadow application's logs:

```bash
kubectl logs deployment/app-shadow
```

Send requests through the configured Istio gateway and verify that both versions receive traffic.

The stable route remains responsible for the production response.

# 🗁 Shadow Deployment and Database Safety

Database interactions require special consideration because mirrored requests may contain write operations.

### 🖆 Duplicate Write Operations

Consider this request:

```http
POST /api/payments
```

If both stable and shadow applications execute the payment operation, the system may create two transactions.

Potential consequences include:

* Duplicate payments.
* Duplicate orders.
* Repeated notifications.
* Duplicate emails.
* Inconsistent inventory updates.
* Conflicting database records.

Shadow deployments must prevent such side effects.

### 🖆 Strategies for Safe Shadow Processing

**Use isolated databases**

The shadow application can process requests against a separate test database populated with suitable representative data.

**Use read-only access**

Restrict shadow application permissions when testing read behavior.

**Mock external services**

Replace payment gateways, email providers, and other external systems with controlled test implementations.

**Suppress side effects**

Disable production notifications, job publishing, and external writes in the shadow environment.

**Use sanitized test data**

Remove or transform sensitive information before forwarding production requests.

**Make operations idempotent**

Where applicable, use idempotency keys and duplicate-operation protection. This is useful but does not replace isolation and side-effect controls.

### 🖆 Example: Read-Only Database User

A PostgreSQL shadow application can use a restricted database account.

Example:

```sql
CREATE ROLE shadow_reader LOGIN PASSWORD 'replace-with-secret';

GRANT CONNECT ON DATABASE appdb TO shadow_reader;

GRANT USAGE ON SCHEMA public TO shadow_reader;

GRANT SELECT ON ALL TABLES IN SCHEMA public TO shadow_reader;
```

Configure default privileges for future tables as appropriate:

```sql
ALTER DEFAULT PRIVILEGES IN SCHEMA public
GRANT SELECT ON TABLES TO shadow_reader;
```

Store credentials in a secret manager rather than committing them to source control.

A read-only database role prevents many database writes, but it does not prevent external side effects such as HTTP requests or message publishing.

# 🗁 Comparing Stable and Shadow Results

The main purpose of shadow deployment is to understand how the new application version behaves under real production request patterns.

### 🖆 Functional Comparison

Compare:

* HTTP response status.
* Response structure.
* Business logic output.
* Data transformation.
* Validation behavior.
* Error handling.

Example:

| Test Case | Stable | Shadow |
|---|---|---|
| Valid request | 200 | 200 |
| Invalid request | 400 | 400 |
| Missing record | 404 | 404 |
| Internal failure | 500 | 500 |

Differences should be reviewed to determine whether they are expected or indicate regressions.

### 🖆 Performance Comparison

Compare:

* Average response time.
* p50 latency.
* p95 latency.
* p99 latency.
* CPU utilization.
* Memory consumption.
* Database query duration.

Example:

| Metric | Stable | Shadow |
|---|---:|---:|
| Average latency | 120 ms | 110 ms |
| p95 latency | 250 ms | 230 ms |
| Error rate | 0.2% | 0.3% |
| CPU utilization | 45% | 50% |

The shadow version is faster in this example, but it has a slightly higher error rate. The results require further investigation rather than an automatic promotion decision.

### 🖆 Response Diffing

A response comparison system can identify differences between stable and shadow outputs.

Example:

Stable response:

```json
{
  "id": 101,
  "name": "Laptop",
  "price": 1200
}
```

Shadow response:

```json
{
  "id": 101,
  "name": "Laptop",
  "price": 1250
}
```

The price difference may be intentional or may indicate a regression.

Response comparison should normalize expected differences such as:

* Timestamps.
* Random identifiers.
* Request-specific tokens.
* Ordering of unordered collections.
* Environment-specific metadata.

# 🗁 Advantages of Shadow Deployment

### 🖆 Real Production Traffic

The new version processes realistic production requests rather than relying exclusively on synthetic test data.

### 🖆 No Direct User Exposure

Shadow responses are not returned to users, so new application behavior does not directly affect their visible responses.

### 🖆 Early Regression Detection

Teams can identify differences in business logic, performance, and error handling before promoting a release.

### 🖆 Performance Evaluation

The shadow version can be evaluated using realistic request patterns and production-scale workloads.

### 🖆 Safer Release Validation

The technique provides additional confidence before moving to canary or full production deployment.

# 🗁 Disadvantages of Shadow Deployment

### 🖆 Additional Infrastructure Costs

The shadow environment requires compute, memory, networking, and monitoring resources.

### 🖆 Increased Traffic Volume

Duplicating production requests increases processing and network load.

### 🖆 Side-Effect Risks

Write operations and external integrations can create duplicate or unintended effects unless isolated.

### 🖆 Data Privacy Challenges

Copied requests may contain sensitive user information.

Data minimization, authorization, encryption, and sanitization are important.

### 🖆 Result Comparison Complexity

Some response differences are expected, while others represent genuine defects.

Automated comparison systems need suitable normalization and domain-specific rules.

### 🖆 Does Not Guarantee Production Readiness

The shadow application may process requests successfully but still fail when it becomes responsible for production responses.

For example, the shadow environment may not have identical traffic routing, resource constraints, or write permissions.

# 🗁 Shadow Deployment vs Canary Deployment

Both strategies expose a new version to real production request patterns, but they differ in how responses are used.

| Characteristic | Shadow | Canary |
|---|---|---|
| New version receives production requests | Yes, copied requests | Yes, selected live requests |
| New version responses reach users | No | Yes |
| Stable version serves users | Yes | Yes, for remaining traffic |
| User impact | Indirect | Direct for canary users |
| Main purpose | Observe and compare behavior | Validate a release with real users |
| Side-effect isolation | Essential | Depends on application behavior |
| Promotion | Usually followed by another strategy | Gradual traffic increase |

Shadow deployment is useful before canary deployment when teams want to evaluate new behavior without exposing users to the new response.

# 🗁 Shadow Deployment Best Practices

### 🖆 Isolate Shadow Side Effects

Never allow copied requests to unintentionally execute production write operations or external actions.

### 🖆 Protect Sensitive Data

Minimize copied request data and apply appropriate data protection controls.

### 🖆 Monitor Both Versions Independently

Use separate metrics and logs for stable and shadow applications.

### 🖆 Use Representative Traffic

Ensure the copied requests represent realistic production workloads.

### 🖆 Control Mirroring Volume

Start with a manageable percentage of mirrored traffic and increase it based on available capacity.

### 🖆 Compare Meaningful Results

Normalize expected differences and focus on business-critical response fields.

### 🖆 Validate Resource Capacity

Account for the additional CPU, memory, database, and network load caused by request duplication.

### 🖆 Define Promotion Criteria

Document performance, correctness, and reliability requirements before starting shadow testing.

### 🖆 Keep Shadow Infrastructure Separate

Use separate application workloads and appropriately isolated dependencies.

### 🖆 Combine with Other Deployment Strategies

A practical release process may look like:

```text
Build New Version
       |
       v
Automated Testing
       |
       v
Shadow Deployment
       |
       v
Analyze Production Traffic
       |
       v
Canary Deployment
       |
       v
Full Production Release
```

# 🗁 Practical Exercises

### 🖆 Exercise: Request Mirroring with Nginx

1. Create a stable application version.
2. Create a new shadow application version.
3. Run both versions on separate ports.
4. Configure Nginx request mirroring.
5. Send HTTP requests through Nginx.
6. Verify that stable receives the original request.
7. Verify that shadow receives the copied request.
8. Confirm that only the stable response reaches the user.
9. Inspect logs from both applications.

### 🖆 Exercise: Safe Shadow Database Access

1. Create a test PostgreSQL database.
2. Create a restricted database user.
3. Grant read-only permissions.
4. Configure the shadow application to use that account.
5. Send mirrored read requests.
6. Attempt a write operation.
7. Verify that the database rejects unauthorized writes.
8. Document the permission model.

### 🖆 Exercise: Response Comparison

1. Create two API versions.
2. Send identical requests to both versions.
3. Capture both responses.
4. Compare HTTP status codes.
5. Compare response fields.
6. Normalize timestamps and random identifiers.
7. Identify unexpected differences.
8. Document whether the new version is ready for canary testing.

### 🖆 Exercise: Shadow Deployment with Kubernetes

1. Create stable and shadow Deployments.
2. Configure Istio traffic mirroring.
3. Route normal traffic to stable.
4. Mirror a portion of requests to shadow.
5. Inspect both application logs.
6. Compare application metrics.
7. Disable mirroring.
8. Document the deployment results.

# 🗁 Key Takeaways

* Shadow deployment duplicates production requests to a new application version.
* The stable application continues serving real users.
* Shadow responses are not returned to users.
* Request mirroring enables realistic production behavior testing.
* Nginx and service meshes can implement traffic mirroring.
* Kubernetes can use Istio or other traffic-management solutions for shadow deployments.
* Database writes and external side effects must be isolated.
* Sensitive request data must be handled appropriately.
* Response comparison helps identify functional differences.
* Shadow deployment increases infrastructure and processing requirements.
* It is useful for validating a new version before canary or full production deployment.
