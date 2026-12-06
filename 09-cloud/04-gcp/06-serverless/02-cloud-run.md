# Google Cloud Run

Google Cloud Run is a fully managed serverless platform for running containerized applications, APIs, websites, and background services.

It allows developers to deploy applications packaged as containers without managing virtual machines, Kubernetes clusters, or server infrastructure.

Cloud Run automatically provisions execution capacity, scales applications according to demand, and integrates with Google Cloud services.

It supports several deployment approaches, including deploying container images and deploying source code through supported build workflows.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Understand Google Cloud Run and its architecture.
* Explain serverless container execution.
* Understand Cloud Run services, jobs, and worker pools.
* Deploy containerized applications.
* Configure container ports, resources, and environment variables.
* Manage revisions and traffic splitting.
* Configure authentication and IAM.
* Connect Cloud Run to databases and other Google Cloud services.
* Configure networking and VPC access.
* Monitor application performance and troubleshoot deployments.
* Understand Cloud Run scaling and pricing.
* Apply production deployment best practices.

# 🗁 What Is Google Cloud Run?

Cloud Run is a managed platform that executes containerized workloads.

Developers package an application into a container image and deploy it to Cloud Run.

Google Cloud manages the infrastructure required to execute the container.

A typical workflow is:

1. Develop an application.
2. Create a container image.
3. Store the image in Artifact Registry.
4. Deploy the image to Cloud Run.
5. Configure application access.
6. Monitor application performance.

```mermaid
flowchart TD
    A["Application Source Code"]
    A --> B["Container Image"]
    B --> C["Artifact Registry"]
    C --> D["Cloud Run"]
    D --> E["Application Execution"]
    E --> F["HTTP Requests"]
```

# 🗁 Why Use Cloud Run?

Cloud Run provides several advantages.

**Serverless infrastructure**

Developers do not need to manage virtual machines or Kubernetes clusters.

**Container portability**

Applications can be packaged into containers and deployed consistently.

**Automatic scaling**

Cloud Run can scale execution instances according to workload demand.

**Scale to zero**

Services configured for scale-to-zero can scale down to zero instances when there is no traffic.

**Managed HTTPS**

Cloud Run provides HTTPS endpoints for supported service deployments.

**Revision management**

Deployments create revisions that can be tested, monitored, and used for traffic management.

**Google Cloud integration**

Cloud Run integrates with IAM, Cloud Logging, Cloud Monitoring, Artifact Registry, Secret Manager, Pub/Sub, Cloud SQL, and other services.

# 🗁 Cloud Run Architecture

Cloud Run provides a managed execution environment for containerized applications.

Its architecture includes:

* Container images.
* Cloud Run services.
* Revisions.
* Execution instances.
* Request routing.
* IAM authentication.
* Logging and monitoring.

```mermaid
flowchart TD
    A["Client"]
    A --> B["HTTPS Endpoint"]
    B --> C["Cloud Run Service"]
    C --> D["Revision"]
    D --> E["Container Instance"]
    E --> F["Application"]
    F --> G["Database"]
    F --> H["External Services"]
    F --> I["Cloud Logging"]
```

# 🗁 Cloud Run Resource Types

Cloud Run provides different resource types for different execution models.

| Resource | Purpose | Typical Workload |
|---|---|---|
| Cloud Run services | Handle HTTP requests and supported event-driven invocations | APIs, websites, webhooks |
| Cloud Run jobs | Execute tasks that run to completion | Batch processing, migrations |
| Cloud Run worker pools | Run continuously available background workers | Queue consumers, persistent background processing |

Choose the resource type according to the workload's execution requirements.

# 🗁 Cloud Run Services

A Cloud Run service runs a containerized application and exposes an HTTPS endpoint.

Services are appropriate for applications that need to respond to HTTP requests.

Examples include:

* REST APIs.
* Backend applications.
* Web applications.
* Authentication services.
* Webhooks.
* Microservices.

A service can scale to handle incoming requests according to its configuration.

```mermaid
flowchart TD
    A["Client Request"]
    A --> B["Cloud Run Service"]
    B --> C["Instance"]
    C --> D["Container"]
    D --> E["Application"]
    E --> F["HTTP Response"]
```

# 🗁 Cloud Run Jobs

Cloud Run jobs execute containers that perform tasks and then exit.

Unlike services, jobs are not designed to continuously handle HTTP requests.

Common use cases include:

* Database migrations.
* Data processing.
* Scheduled maintenance.
* Report generation.
* File conversion.
* Batch operations.

A job can execute multiple tasks in parallel, depending on its task configuration.

```mermaid
flowchart TD
    A["Job Execution"]
    A --> B["Task 1"]
    A --> C["Task 2"]
    A --> D["Task 3"]
    B --> E["Task Completion"]
    C --> E
    D --> E
```

# 🗁 Cloud Run Worker Pools

Worker pools support continuously running background workloads.

They are suitable for applications that need persistent background execution rather than request-driven scaling.

Examples include:

* Message consumers.
* Queue processors.
* Long-running background workers.
* Continuous data processing.

Worker pools have a different execution and scaling model from Cloud Run services and jobs.

# 🗁 Cloud Run vs Cloud Run Functions

Cloud Run and Cloud Run functions are closely related services.

Cloud Run provides a container-oriented deployment model, while Cloud Run functions provides a function-oriented programming and deployment experience.

| Feature | Cloud Run | Cloud Run Functions |
|---|---|---|
| Deployment model | Container or supported source deployment | Function source |
| Application structure | Full application or service | Function handler |
| Runtime control | Container configuration | Function runtime and framework |
| HTTP support | Yes | Yes |
| Event-driven integration | Supported integrations | Function-oriented event triggers |
| Best suited for | APIs, web applications, microservices | Individual event handlers and lightweight functions |

A function can be a good choice for a focused event handler. Cloud Run is often more appropriate when the application needs control over the container and application server.

# 🗁 Cloud Run vs Compute Engine

| Feature | Cloud Run | Compute Engine |
|---|---|---|
| Infrastructure | Fully managed | Virtual machines |
| Deployment | Containers | VM images and applications |
| Scaling | Managed and configurable | Manual or autoscaling |
| Operating system | Managed execution environment | Customer-managed |
| Control | Application and container focused | Infrastructure and OS control |
| Maintenance | Reduced infrastructure maintenance | VM administration required |
| Typical use | APIs and containerized applications | Custom servers and specialized workloads |

# 🗁 Cloud Run vs Google Kubernetes Engine

| Feature | Cloud Run | Google Kubernetes Engine |
|---|---|---|
| Infrastructure management | Fully managed execution platform | Managed Kubernetes control plane and nodes |
| Orchestration | Abstracted | Kubernetes |
| Deployment unit | Container image | Kubernetes workloads |
| Scaling | Managed service scaling | Kubernetes autoscaling mechanisms |
| Configuration complexity | Lower | Higher |
| Control | Application-oriented | Cluster and workload-oriented |
| Best suited for | Serverless container applications | Complex container orchestration |

Cloud Run is useful when teams want to run containers without managing Kubernetes infrastructure.

GKE is appropriate when applications require Kubernetes APIs, cluster-level control, or advanced orchestration capabilities.

# 🗁 Container Images

Cloud Run executes container images.

A container image packages an application and its runtime dependencies.

A typical container image includes:

* Application source or compiled artifacts.
* Runtime environment.
* Application dependencies.
* Startup command.
* Configuration defaults.

Cloud Run can deploy images stored in supported container registries, including Artifact Registry.

Example image reference:

```text
asia-south1-docker.pkg.dev/PROJECT_ID/REPOSITORY/api-service:v1
```

# 🗁 Creating a Node.js Application

Create a project directory:

```bash
mkdir cloud-run-api
cd cloud-run-api
```

Create `package.json`:

```json
{
  "name": "cloud-run-api",
  "version": "1.0.0",
  "main": "server.js",
  "scripts": {
    "start": "node server.js"
  },
  "dependencies": {
    "express": "^4.21.0"
  }
}
```

Create `server.js`:

```javascript
const express = require("express");

const app = express();

app.use(express.json());

app.get("/", (req, res) => {
  res.status(200).json({
    message: "Hello from Google Cloud Run",
    service: "cloud-run-api"
  });
});

app.get("/health", (req, res) => {
  res.status(200).json({
    status: "healthy"
  });
});

const port = process.env.PORT || 8080;

app.listen(port, "0.0.0.0", () => {
  console.log(`Server listening on port ${port}`);
});
```

Cloud Run provides the `PORT` environment variable for the container's listening port.

The application must listen on the specified port and bind to an address that accepts incoming container traffic, such as `0.0.0.0`.

# 🗁 Creating a Dockerfile

Create a file named `Dockerfile`:

```dockerfile
FROM node:22-slim

WORKDIR /app

COPY package*.json ./

RUN npm install --omit=dev

COPY . .

ENV NODE_ENV=production

EXPOSE 8080

CMD ["npm", "start"]
```

This Dockerfile:

1. Uses a Node.js base image.
2. Creates an application directory.
3. Copies dependency manifests.
4. Installs production dependencies.
5. Copies application source code.
6. Sets the production environment.
7. Documents the application port.
8. Starts the application.

# 🗁 Container Build

Build the container image:

```bash
docker build -t cloud-run-api:v1 .
```

Run the container locally:

```bash
docker run --rm \
  -p 8080:8080 \
  cloud-run-api:v1
```

Test the application:

```bash
curl http://localhost:8080
```

Test the health endpoint:

```bash
curl http://localhost:8080/health
```

# 🗁 Container Registry

Artifact Registry is the recommended Google Cloud service for storing container images.

Create a Docker repository:

```bash
gcloud artifacts repositories create cloud-run-repo \
  --repository-format=docker \
  --location=asia-south1 \
  --description="Cloud Run container images"
```

Configure Docker authentication:

```bash
gcloud auth configure-docker asia-south1-docker.pkg.dev
```

Tag the image:

```bash
docker tag cloud-run-api:v1 \
  asia-south1-docker.pkg.dev/PROJECT_ID/cloud-run-repo/cloud-run-api:v1
```

Push the image:

```bash
docker push \
  asia-south1-docker.pkg.dev/PROJECT_ID/cloud-run-repo/cloud-run-api:v1
```

Replace `PROJECT_ID` with the actual Google Cloud project ID.

# 🗁 Deploying a Cloud Run Service

Enable the required API:

```bash
gcloud services enable run.googleapis.com
```

Deploy the container image:

```bash
gcloud run deploy cloud-run-api \
  --image=asia-south1-docker.pkg.dev/PROJECT_ID/cloud-run-repo/cloud-run-api:v1 \
  --region=asia-south1 \
  --platform=managed \
  --port=8080 \
  --allow-unauthenticated
```

The `--allow-unauthenticated` option makes the service publicly invokable.

For private services, omit that option and configure the appropriate IAM permissions.

Retrieve the service URL:

```bash
gcloud run services describe cloud-run-api \
  --region=asia-south1 \
  --format="value(status.url)"
```

Test the service:

```bash
curl SERVICE_URL
```

# 🗁 Deploying Directly from Source

Cloud Run supports source-based deployment through its build workflow.

For example:

```bash
gcloud run deploy cloud-run-api \
  --source=. \
  --region=asia-south1 \
  --allow-unauthenticated
```

Cloud Build and the supported buildpacks workflow can build the application into a container image.

Source deployment is convenient when a Dockerfile is unnecessary or when the supported buildpack configuration is sufficient.

Use a Dockerfile when the application needs explicit control over the container image.

# 🗁 Cloud Run Configuration

A Cloud Run service can be configured through several deployment settings.

Important settings include:

* Region.
* Container image.
* Container port.
* CPU.
* Memory.
* Request timeout.
* Concurrency.
* Minimum instances.
* Maximum instances.
* Authentication.
* Environment variables.
* Service account.
* Networking.

Configuration should reflect application requirements and downstream service capacity.

# 🗁 CPU and Memory

Cloud Run allows developers to configure CPU and memory resources for container instances.

CPU allocation affects application processing capacity.

Memory allocation affects the amount of memory available to the container.

Example deployment:

```bash
gcloud run deploy cloud-run-api \
  --image=IMAGE_URL \
  --region=asia-south1 \
  --cpu=2 \
  --memory=1Gi
```

Resource sizing should consider:

* Application runtime overhead.
* Request complexity.
* Concurrent requests.
* Dependency usage.
* Memory-intensive operations.
* Expected traffic.

Insufficient memory can cause the container to terminate due to an out-of-memory condition.

# 🗁 Container Port

Cloud Run provides the `PORT` environment variable.

The application must listen on this port.

Example:

```javascript
const port = process.env.PORT || 8080;

app.listen(port, "0.0.0.0");
```

A frequent deployment error occurs when an application listens on a different port or binds only to `127.0.0.1`.

# 🗁 Request Timeout

Cloud Run services support configurable request timeouts.

The timeout determines how long Cloud Run waits for a request to complete before treating it as timed out.

Example:

```bash
gcloud run deploy cloud-run-api \
  --image=IMAGE_URL \
  --region=asia-south1 \
  --timeout=300
```

The maximum supported timeout depends on the Cloud Run service configuration and current platform limits.

For long-running operations, consider asynchronous processing rather than keeping an HTTP request open.

# 🗁 Request Concurrency

Concurrency defines how many requests a single instance can process simultaneously.

Example:

```bash
gcloud run deploy cloud-run-api \
  --image=IMAGE_URL \
  --region=asia-south1 \
  --concurrency=40
```

A higher concurrency value may improve instance utilization.

However, the application must support concurrent execution safely.

Consider:

* Database connection limits.
* Memory consumption.
* CPU utilization.
* Shared application state.
* Thread safety.
* External API rate limits.

# 🗁 Automatic Scaling

Cloud Run automatically adjusts the number of instances according to incoming demand and service configuration.

```mermaid
flowchart TD
    A["Incoming Requests"]
    A --> B["Cloud Run Scaling"]
    B --> C["Instance 1"]
    B --> D["Instance 2"]
    B --> E["Instance 3"]
    C --> F["Application Responses"]
    D --> F
    E --> F
```

Scaling behavior depends on:

* Incoming request volume.
* Request concurrency.
* CPU and memory configuration.
* Minimum instances.
* Maximum instances.
* Regional capacity.
* Application startup behavior.

# 🗁 Minimum Instances

Minimum instances configure a baseline of instances that Cloud Run should maintain.

They can reduce cold-start latency.

Example:

```bash
gcloud run deploy cloud-run-api \
  --image=IMAGE_URL \
  --region=asia-south1 \
  --min=1
```

Maintaining minimum instances can increase costs.

Use this configuration when predictable startup latency is important.

# 🗁 Maximum Instances

Maximum instances limit the number of instances that a service can create under its configured scaling model.

Example:

```bash
gcloud run deploy cloud-run-api \
  --image=IMAGE_URL \
  --region=asia-south1 \
  --max=10
```

Maximum instances can help protect:

* Databases.
* External APIs.
* Shared backend systems.
* Limited downstream resources.

A low maximum-instance limit may also cause requests to queue or experience increased latency during traffic spikes.

# 🗁 Environment Variables

Environment variables provide runtime configuration to containers.

Example:

```bash
gcloud run deploy cloud-run-api \
  --image=IMAGE_URL \
  --region=asia-south1 \
  --set-env-vars=NODE_ENV=production,APP_ENV=production
```

Access environment variables in Node.js:

```javascript
const environment = process.env.APP_ENV;

console.log(`Running environment: ${environment}`);
```

Use environment variables for non-sensitive configuration.

Use Secret Manager for credentials and other sensitive values.

# 🗁 Secret Manager Integration

Secret Manager stores sensitive application configuration.

Examples include:

* Database passwords.
* API keys.
* Third-party credentials.
* Private tokens.

Create a secret:

```bash
gcloud secrets create database-password \
  --replication-policy=automatic
```

Add a secret version:

```bash
printf '%s' 'REPLACE_WITH_SECRET' | \
  gcloud secrets versions add database-password \
  --data-file=-
```

Grant access to the Cloud Run service's runtime service account:

```bash
gcloud secrets add-iam-policy-binding database-password \
  --member="serviceAccount:RUN_SERVICE_ACCOUNT" \
  --role="roles/secretmanager.secretAccessor"
```

Configure the secret as an environment variable:

```bash
gcloud run services update cloud-run-api \
  --region=asia-south1 \
  --update-secrets=DB_PASSWORD=database-password:latest
```

The runtime service account must have permission to access the secret.

# 🗁 Cloud Run Service Identity

Cloud Run uses a service account as its runtime identity.

This identity determines which Google Cloud resources the application can access.

For example, an application may need permissions to:

* Read Cloud Storage objects.
* Access Cloud SQL.
* Publish Pub/Sub messages.
* Retrieve Secret Manager secrets.
* Access other Google Cloud APIs.

Create a service account:

```bash
gcloud iam service-accounts create cloud-run-runtime \
  --display-name="Cloud Run Runtime Service Account"
```

Deploy using the service account:

```bash
gcloud run deploy cloud-run-api \
  --image=IMAGE_URL \
  --region=asia-south1 \
  --service-account=cloud-run-runtime@PROJECT_ID.iam.gserviceaccount.com
```

Grant only the permissions required by the application.

# 🗁 IAM Authentication

Cloud Run supports authenticated and unauthenticated service access.

**Public access**

A publicly accessible service can be invoked without Google Cloud IAM authentication.

**Private access**

A private service requires an authorized caller.

To grant an identity permission to invoke a service:

```bash
gcloud run services add-iam-policy-binding cloud-run-api \
  --region=asia-south1 \
  --member="user:developer@example.com" \
  --role="roles/run.invoker"
```

The caller must use an appropriate authentication mechanism when invoking the service.

For service-to-service communication, an identity token with the correct audience is commonly used.

Example:

```bash
curl -H "Authorization: Bearer $(gcloud auth print-identity-token)" \
  SERVICE_URL
```

The identity represented by the token must have permission to invoke the service.

# 🗁 Service Revisions

Each Cloud Run deployment creates a new revision.

A revision represents a specific deployed configuration and container image.

Revisions are immutable after creation.

A service can have multiple revisions.

```mermaid
flowchart TD
    A["Cloud Run Service"]
    A --> B["Revision 1"]
    A --> C["Revision 2"]
    A --> D["Revision 3"]
    B --> E["Container Image v1"]
    C --> F["Container Image v2"]
    D --> G["Container Image v3"]
```

Revisions support:

* Deployment history.
* Traffic splitting.
* Gradual releases.
* Rollbacks.
* Testing new versions.

# 🗁 Traffic Splitting

Cloud Run allows traffic to be distributed between revisions.

For example:

```text
Revision v1: 90%
Revision v2: 10%
```

This supports canary deployments.

Example:

```bash
gcloud run services update-traffic cloud-run-api \
  --region=asia-south1 \
  --to-revisions=REVISION_V1=90,REVISION_V2=10
```

Traffic splitting allows developers to observe a new revision before directing all production traffic to it.

# 🗁 Rollbacks

If a new revision introduces problems, traffic can be redirected to a previous revision.

Example:

```bash
gcloud run services update-traffic cloud-run-api \
  --region=asia-south1 \
  --to-revisions=PREVIOUS_REVISION=100
```

This restores traffic to the previous revision without requiring the application image to be rebuilt.

# 🗁 Cloud Run Networking

Cloud Run services can communicate with public and private services.

Networking capabilities include:

* Public internet connectivity.
* Access to Google Cloud APIs.
* VPC network connectivity.
* Private IP services.
* Hybrid network connectivity through supported architectures.
* Ingress restrictions.

Cloud Run can use Direct VPC egress or a Serverless VPC Access connector, depending on the service configuration and supported region.

# 🗁 Ingress Configuration

Ingress controls which network paths can reach a Cloud Run service.

Common ingress settings include:

| Setting | Purpose |
|---|---|
| All | Accept requests through supported external and internal paths |
| Internal | Restrict access to supported internal network sources |
| Internal and Cloud Load Balancing | Allow internal access and traffic through Cloud Load Balancing |

Ingress restrictions and IAM authentication are separate controls.

A service can require both an allowed network path and an authorized identity.

# 🗁 Egress Configuration

Egress determines how a Cloud Run instance sends outbound traffic.

For private network access, Cloud Run can use VPC connectivity.

Depending on the configuration, outbound traffic can be routed through the VPC network.

This can enable access to:

* Private databases.
* Internal services.
* Private IP endpoints.
* On-premises systems connected to Google Cloud.

# 🗁 Direct VPC Egress

Direct VPC egress allows Cloud Run services to send traffic directly into a VPC network without requiring a Serverless VPC Access connector.

It provides a managed networking integration for supported workloads.

Example configuration:

```bash
gcloud run deploy cloud-run-api \
  --image=IMAGE_URL \
  --region=asia-south1 \
  --network=VPC_NETWORK \
  --subnet=SUBNET_NAME \
  --vpc-egress=private-ranges-only
```

The selected network and subnet must exist and satisfy the service's regional and configuration requirements.

# 🗁 Serverless VPC Access Connector

A Serverless VPC Access connector provides connectivity from supported serverless services to a VPC network.

It can be used when Direct VPC egress is not suitable or when a workload requires connector-based networking.

Connector configuration includes:

* Connector name.
* Region.
* VPC network.
* IP address range.
* Machine configuration and scaling settings.

# 🗁 Cloud SQL Integration

Cloud Run applications can connect to Cloud SQL databases.

Cloud SQL supports managed relational database engines such as:

* PostgreSQL.
* MySQL.
* SQL Server.

Cloud Run can connect through supported Cloud SQL integration mechanisms.

A typical architecture is:

```mermaid
flowchart TD
    A["Client"]
    A --> B["Cloud Run Service"]
    B --> C["Cloud SQL Connector or Supported Connection"]
    C --> D["Cloud SQL"]
    D --> E["PostgreSQL / MySQL / SQL Server"]
```

Important considerations include:

* Cloud SQL connection permissions.
* Database credentials.
* Network connectivity.
* Connection pooling.
* Database connection limits.
* Service account permissions.

Avoid opening excessive database connections when Cloud Run scales horizontally.

# 🗁 Cloud Storage Integration

Cloud Run applications can access Cloud Storage using Google Cloud client libraries.

Typical use cases include:

* Uploading files.
* Downloading objects.
* Generating reports.
* Processing documents.
* Storing application output.

The Cloud Run runtime service account needs the appropriate Cloud Storage permissions.

# 🗁 Pub/Sub Integration

Cloud Run can participate in event-driven architectures through Pub/Sub.

A common architecture uses Pub/Sub to decouple event producers from processing services.

```mermaid
flowchart TD
    A["Application Producer"]
    A --> B["Pub/Sub Topic"]
    B --> C["Push Subscription"]
    C --> D["Cloud Run Service"]
    D --> E["Process Message"]
    E --> F["Database"]
```

Pub/Sub push subscriptions can deliver HTTP requests to Cloud Run endpoints.

For authenticated delivery, configure the subscription's authentication identity and grant the necessary invocation permissions.

# 🗁 Cloud Run Jobs

Cloud Run jobs execute tasks that terminate after completing their work.

Create a job from an existing container image:

```bash
gcloud run jobs create data-processor \
  --image=IMAGE_URL \
  --region=asia-south1 \
  --tasks=5 \
  --parallelism=2
```

Execute the job:

```bash
gcloud run jobs execute data-processor \
  --region=asia-south1
```

List jobs:

```bash
gcloud run jobs list \
  --region=asia-south1
```

Describe a job:

```bash
gcloud run jobs describe data-processor \
  --region=asia-south1
```

Delete a job:

```bash
gcloud run jobs delete data-processor \
  --region=asia-south1
```

Job task count and parallelism should be selected according to workload requirements and downstream capacity.

# 🗁 Scheduled Cloud Run Jobs

Cloud Run jobs can be scheduled through Cloud Scheduler.

A common architecture is:

```mermaid
flowchart TD
    A["Cloud Scheduler"]
    A --> B["Scheduled Trigger"]
    B --> C["Cloud Run Job Execution"]
    C --> D["Task Processing"]
    D --> E["Completion"]
```

This is useful for:

* Daily report generation.
* Database maintenance.
* Scheduled data imports.
* Periodic cleanup.
* Batch processing.

# 🗁 Cloud Run Worker Pools

Worker pools are intended for continuous background processing.

They can execute workloads that need to remain active independently of HTTP requests.

Examples include:

* Queue consumers.
* Message processing systems.
* Persistent background services.
* Continuous workload processing.

Choose worker pools when the workload's execution model does not fit the request-driven model of Cloud Run services or the run-to-completion model of Cloud Run jobs.

# 🗁 Health Checks

Health checks help Cloud Run determine whether container instances are ready and operating correctly.

Cloud Run supports startup and liveness probes.

**Startup probe**

Determines whether the container has started successfully.

**Liveness probe**

Determines whether the container is still healthy and should continue running.

Example configuration concept:

```yaml
startupProbe:
  httpGet:
    path: /health
    port: 8080
  initialDelaySeconds: 0
  periodSeconds: 5
  failureThreshold: 12

livenessProbe:
  httpGet:
    path: /health
    port: 8080
  periodSeconds: 10
  failureThreshold: 3
```

Probe configuration must be applied using a supported Cloud Run service configuration or deployment mechanism.

# 🗁 Monitoring and Logging

Cloud Run integrates with Cloud Logging and Cloud Monitoring.

Important monitoring metrics include:

* Request count.
* Request latency.
* Request error rate.
* Container instance count.
* CPU utilization.
* Memory utilization.
* Container startup latency.
* Container execution behavior.
* Job execution status.

Monitoring allows developers to identify performance and reliability issues.

# 🗁 Viewing Cloud Run Logs

Read service logs:

```bash
gcloud run services logs read cloud-run-api \
  --region=asia-south1
```

You can also inspect logs through the Google Cloud Console.

Cloud Logging queries can filter Cloud Run service logs using resource types and service labels.

# 🗁 Application Logging

Node.js applications can write logs using standard output and standard error.

Example:

```javascript
app.get("/", (req, res) => {
  console.log("Request received");

  res.status(200).json({
    message: "Cloud Run application is running"
  });
});

app.use((error, req, res, next) => {
  console.error("Application error", error);

  res.status(500).json({
    error: "Internal server error"
  });
});
```

Use structured logging for production applications.

Avoid logging sensitive credentials or personal information.

# 🗁 Cloud Run Costs

Cloud Run pricing depends on the selected execution model and configuration.

Relevant cost factors include:

* CPU allocation.
* Memory allocation.
* Request volume.
* Execution duration.
* Instance allocation model.
* Minimum instances.
* Job execution resources.
* Networking and egress.
* Other integrated Google Cloud services.

Scale-to-zero can reduce costs for workloads with periods of inactivity.

Minimum instances can improve latency but may increase costs.

Use the Google Cloud Pricing Calculator to estimate workload expenses.

# 🗁 Deployment Strategies

Cloud Run supports multiple deployment strategies.

**Direct deployment**

Deploy a new revision and direct traffic to it.

**Canary deployment**

Send a small percentage of traffic to a new revision.

**Blue-green deployment**

Deploy a new revision and switch traffic after validation.

**Rollback**

Redirect traffic to a previously deployed revision.

```mermaid
flowchart TD
    A["New Application Version"]
    A --> B["Deploy New Revision"]
    B --> C["Test Revision"]
    C --> D{"Healthy?"}
    D -->|Yes| E["Increase Traffic"]
    D -->|No| F["Rollback"]
    E --> G["Full Production Traffic"]
```

# 🗁 CI/CD Integration

Cloud Run can be integrated with automated deployment pipelines.

A typical workflow includes:

1. Developer pushes source code.
2. CI pipeline runs tests.
3. Container image is built.
4. Security and dependency checks run.
5. Image is pushed to Artifact Registry.
6. Cloud Run receives a new deployment.
7. Deployment health is verified.
8. Traffic is gradually shifted.

```mermaid
flowchart TD
    A["Git Repository"]
    A --> B["CI Pipeline"]
    B --> C["Automated Tests"]
    C --> D["Build Container"]
    D --> E["Artifact Registry"]
    E --> F["Deploy Cloud Run Revision"]
    F --> G["Deployment Verification"]
    G --> H["Traffic Management"]
```

# 🗁 Troubleshooting Cloud Run

When a deployment or application fails, inspect the container, service configuration, IAM permissions, networking, and application logs.

Important checks include:

1. Verify the deployment completed.
2. Confirm the container image exists.
3. Check container startup logs.
4. Verify the application listens on the `PORT` environment variable.
5. Ensure the application binds to `0.0.0.0`.
6. Inspect CPU and memory allocation.
7. Check request timeout settings.
8. Verify the service URL.
9. Check authentication and IAM permissions.
10. Inspect ingress restrictions.
11. Check VPC connectivity.
12. Verify Secret Manager permissions.
13. Inspect database connection configuration.
14. Check container concurrency.
15. Review revision traffic allocation.
16. Inspect application exceptions.
17. Verify external service availability.

# 🗁 Common Cloud Run Problems

| Problem | Possible Cause | Solution |
|---|---|---|
| Container fails to start | Incorrect startup command | Inspect container logs and startup configuration |
| Container fails to listen | Incorrect port or host binding | Use `PORT` and bind to `0.0.0.0` |
| HTTP 403 | Invocation permission missing | Grant the appropriate invoker permission |
| HTTP 404 | Incorrect route or endpoint | Verify service URL and application routing |
| HTTP 500 | Application exception | Inspect application logs |
| HTTP 503 | Capacity or startup problem | Inspect instance scaling and container health |
| Request timeout | Slow application or dependency | Optimize processing and review timeout |
| Out-of-memory termination | Insufficient memory | Increase memory or optimize application |
| Database connection failure | IAM or network configuration | Verify database connectivity and permissions |
| Secret access denied | Missing Secret Manager role | Grant the runtime service account access |
| Unexpected latency | Cold starts or overloaded instances | Review startup, concurrency, and scaling |
| Revision receives no traffic | Traffic allocation configuration | Inspect service traffic settings |

# 🗁 Production Best Practices

* Use small and efficient container images.
* Prefer multi-stage Docker builds where appropriate.
* Pin dependency versions.
* Use supported runtime base images.
* Avoid running applications as root when possible.
* Keep container images and dependencies updated.
* Use dedicated runtime service accounts.
* Apply least-privilege IAM permissions.
* Use Secret Manager for sensitive configuration.
* Configure appropriate CPU and memory.
* Set concurrency according to application behavior.
* Configure maximum instances to protect downstream systems.
* Use minimum instances when latency requirements justify them.
* Implement startup and liveness probes where appropriate.
* Use structured logging.
* Monitor latency, errors, and resource consumption.
* Use revisions for safe deployments.
* Apply canary or blue-green release strategies.
* Configure ingress and egress deliberately.
* Reuse database connections where appropriate.
* Implement graceful shutdown behavior.
* Avoid storing persistent application state in container memory or the writable container filesystem.
* Use Cloud Run jobs for run-to-completion workloads.
* Use worker pools for continuous background workloads.

# 🗁 Practical Lab: Deploy an Express API

In this lab, you will build a Node.js Express API, containerize it, deploy it to Cloud Run, test its endpoints, and inspect its logs.

**Requirements**

* Google Cloud project.
* Billing enabled.
* Google Cloud CLI.
* Docker.
* Node.js.
* Appropriate Google Cloud IAM permissions.

**Step 1: Set the project**

```bash
gcloud config set project YOUR_PROJECT_ID
```

**Step 2: Enable required APIs**

```bash
gcloud services enable \
  run.googleapis.com \
  artifactregistry.googleapis.com \
  cloudbuild.googleapis.com
```

**Step 3: Create a project directory**

```bash
mkdir cloud-run-lab
cd cloud-run-lab
```

**Step 4: Create `package.json`**

```json
{
  "name": "cloud-run-lab",
  "version": "1.0.0",
  "main": "server.js",
  "scripts": {
    "start": "node server.js"
  },
  "dependencies": {
    "express": "^4.21.0"
  }
}
```

**Step 5: Create `server.js`**

```javascript
const express = require("express");

const app = express();

app.use(express.json());

app.get("/", (req, res) => {
  res.json({
    message: "Hello from Cloud Run",
    environment: process.env.APP_ENV || "development"
  });
});

app.get("/users", (req, res) => {
  res.json([
    {
      id: 1,
      name: "Muhammad"
    },
    {
      id: 2,
      name: "Developer"
    }
  ]);
});

app.get("/health", (req, res) => {
  res.status(200).json({
    status: "healthy"
  });
});

const port = process.env.PORT || 8080;

app.listen(port, "0.0.0.0", () => {
  console.log(`Application listening on ${port}`);
});
```

**Step 6: Create `Dockerfile`**

```dockerfile
FROM node:22-slim

WORKDIR /app

COPY package*.json ./

RUN npm install --omit=dev

COPY . .

ENV NODE_ENV=production

EXPOSE 8080

CMD ["npm", "start"]
```

**Step 7: Build the container**

```bash
docker build -t cloud-run-lab:v1 .
```

**Step 8: Test locally**

```bash
docker run --rm \
  -p 8080:8080 \
  cloud-run-lab:v1
```

Test the API:

```bash
curl http://localhost:8080
```

```bash
curl http://localhost:8080/users
```

```bash
curl http://localhost:8080/health
```

**Step 9: Create an Artifact Registry repository**

```bash
gcloud artifacts repositories create cloud-run-lab \
  --repository-format=docker \
  --location=asia-south1 \
  --description="Cloud Run lab images"
```

**Step 10: Configure Docker authentication**

```bash
gcloud auth configure-docker asia-south1-docker.pkg.dev
```

**Step 11: Tag the image**

```bash
docker tag cloud-run-lab:v1 \
  asia-south1-docker.pkg.dev/PROJECT_ID/cloud-run-lab/cloud-run-lab:v1
```

**Step 12: Push the image**

```bash
docker push \
  asia-south1-docker.pkg.dev/PROJECT_ID/cloud-run-lab/cloud-run-lab:v1
```

**Step 13: Deploy the service**

```bash
gcloud run deploy cloud-run-lab \
  --image=asia-south1-docker.pkg.dev/PROJECT_ID/cloud-run-lab/cloud-run-lab:v1 \
  --region=asia-south1 \
  --port=8080 \
  --cpu=1 \
  --memory=512Mi \
  --allow-unauthenticated
```

**Step 14: Retrieve the service URL**

```bash
gcloud run services describe cloud-run-lab \
  --region=asia-south1 \
  --format="value(status.url)"
```

**Step 15: Test the deployed API**

```bash
curl SERVICE_URL
```

```bash
curl SERVICE_URL/users
```

```bash
curl SERVICE_URL/health
```

**Step 16: Inspect service logs**

```bash
gcloud run services logs read cloud-run-lab \
  --region=asia-south1
```

**Step 17: Inspect revisions**

```bash
gcloud run revisions list \
  --service=cloud-run-lab \
  --region=asia-south1
```

**Step 18: Clean up**

Delete the Cloud Run service:

```bash
gcloud run services delete cloud-run-lab \
  --region=asia-south1
```

Delete the Artifact Registry repository if it is no longer needed:

```bash
gcloud artifacts repositories delete cloud-run-lab \
  --location=asia-south1
```

**Expected Result**

You should have:

* Created a Node.js Express API.
* Built a Docker container.
* Tested the container locally.
* Created an Artifact Registry repository.
* Pushed the container image.
* Deployed a Cloud Run service.
* Tested HTTP endpoints.
* Inspected logs and revisions.
* Cleaned up deployed resources.

# 🗁 Knowledge Check

1. What is Google Cloud Run?
2. What is serverless container execution?
3. What is the difference between Cloud Run services and Cloud Run jobs?
4. What are Cloud Run worker pools?
5. What is the difference between Cloud Run and Cloud Run functions?
6. What is a container image?
7. What is Artifact Registry?
8. Why must a Cloud Run application listen on the `PORT` environment variable?
9. Why should an application bind to `0.0.0.0`?
10. What is the purpose of a Dockerfile?
11. How can you deploy a container image to Cloud Run?
12. What is source-based deployment?
13. What is request concurrency?
14. What are minimum instances?
15. What are maximum instances?
16. What is a cold start?
17. What is the purpose of environment variables?
18. Why should Secret Manager be used for sensitive configuration?
19. What is a Cloud Run runtime service account?
20. What is the purpose of the Cloud Run Invoker role?
21. What is a Cloud Run revision?
22. How does traffic splitting work?
23. How can you roll back a deployment?
24. What is the difference between ingress and egress?
25. What is Direct VPC egress?
26. How can Cloud Run connect to Cloud SQL?
27. How can Pub/Sub deliver messages to Cloud Run?
28. What is the purpose of Cloud Run health checks?
29. Which metrics are useful for monitoring Cloud Run?
30. What factors influence Cloud Run costs?
31. When should you use Cloud Run jobs?
32. When should you use worker pools?
33. How can you troubleshoot a container startup failure?
34. Why is connection pooling important when Cloud Run scales?
35. Which deployment strategies help reduce production release risk?

# 🗁 Official Documentation

* [Cloud Run Documentation](https://cloud.google.com/run/docs)
* [Cloud Run Overview](https://cloud.google.com/run/docs/overview/what-is-cloud-run)
* [Quickstart: Deploy a Container](https://cloud.google.com/run/docs/quickstarts/deploy-container)
* [Deploy from Source](https://cloud.google.com/run/docs/deploying-source-code)
* [Container Contract](https://cloud.google.com/run/docs/container-contract)
* [Cloud Run Services](https://cloud.google.com/run/docs/overview/what-is-cloud-run)
* [Cloud Run Jobs](https://cloud.google.com/run/docs/create-jobs)
* [Cloud Run Worker Pools](https://cloud.google.com/run/docs/overview/what-is-cloud-run#worker-pools)
* [Cloud Run Configuration](https://cloud.google.com/run/docs/configuring)
* [Cloud Run IAM](https://cloud.google.com/run/docs/securing/managing-access)
* [Cloud Run Networking](https://cloud.google.com/run/docs/configuring/connecting-vpc)
* [Direct VPC Egress](https://cloud.google.com/run/docs/configuring/connecting-vpc)
* [Cloud Run Revisions](https://cloud.google.com/run/docs/managing/revisions)
* [Cloud Run Traffic Management](https://cloud.google.com/run/docs/rollouts-rollbacks-traffic-migration)
* [Cloud Run Monitoring](https://cloud.google.com/run/docs/monitoring)
* [Cloud Run Pricing](https://cloud.google.com/run/pricing)
* [Artifact Registry Documentation](https://cloud.google.com/artifact-registry/docs)
