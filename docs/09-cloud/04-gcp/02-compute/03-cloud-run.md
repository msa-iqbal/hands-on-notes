# Cloud Run

**Google Cloud Run** is a fully managed application platform that runs containerized workloads without requiring users to manage virtual machine infrastructure.

Cloud Run allows developers to deploy applications packaged as containers and expose them through HTTPS endpoints. Google Cloud manages the underlying infrastructure, container execution environment, scaling, and request routing.

Cloud Run is designed for modern application architectures, including REST APIs, microservices, web applications, event-driven services, and background processing.

Unlike traditional virtual machines, Cloud Run abstracts server management. Developers primarily focus on application code, container images, configuration, and deployment.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Understand Cloud Run and its architecture.
* Explain Cloud Run services, jobs, and worker pools.
* Understand container-based deployment.
* Deploy applications using Google Cloud CLI.
* Configure environment variables and secrets.
* Understand autoscaling and concurrency.
* Configure authentication and networking.
* Monitor Cloud Run applications.
* Apply security and cost optimization practices.

# 🗁 What Is Cloud Run?

Cloud Run is a managed platform for running containerized applications.

You provide a container image, and Cloud Run runs it using managed infrastructure.

For example, a developer can package a Node.js REST API into a Docker image and deploy it to Cloud Run.

```text
Developer
   │
   ▼
Container Image
   │
   ▼
Artifact Registry
   │
   ▼
Cloud Run Service
   │
   ├── Container Instance 1
   ├── Container Instance 2
   └── Container Instance 3
```

Cloud Run automatically manages the execution environment and can adjust the number of active instances according to incoming requests and configured scaling limits.

# 🗁 Cloud Run Architecture

Cloud Run uses container images to deploy applications.

```mermaid
flowchart TD
    A["Developer"]
    A --> B["Application Source Code"]
    B --> C["Build Container Image"]
    C --> D["Artifact Registry"]
    D --> E["Cloud Run"]
    E --> F["HTTPS Endpoint"]
    F --> G["Incoming Requests"]
    G --> H["Container Instances"]
    H --> I["Application Response"]
```

The architecture separates application development, container packaging, image storage, and application execution.

# 🗁 Cloud Run Components

Cloud Run provides several execution models.

**Cloud Run services**

Services run containerized applications that respond to HTTP requests or supported event-driven invocations.

Common examples include:

* REST APIs.
* Web applications.
* Backend services.
* Microservices.
* Webhook receivers.

**Cloud Run jobs**

Jobs execute containers that perform finite tasks and terminate when the work is complete.

Common examples include:

* Database migration tasks.
* Batch processing.
* Scheduled reports.
* Data imports.
* Periodic maintenance.

**Cloud Run worker pools**

Worker pools run continuously available container instances for workloads that do not primarily use the request-driven service model.

Examples include:

* Message consumers.
* Background workers.
* Long-running processing services.
* Queue-processing applications.

The execution model should match the application's workload characteristics.

# 🗁 Cloud Run Services

A Cloud Run service is a managed deployment unit that exposes an application endpoint.

A service consists of revisions.

Each revision represents a specific deployment configuration and container image.

For example:

```text
Cloud Run Service: ecommerce-api
│
├── Revision 1
│   └── Container Image: ecommerce-api:v1
│
├── Revision 2
│   └── Container Image: ecommerce-api:v2
│
└── Revision 3
    └── Container Image: ecommerce-api:v3
```

Cloud Run supports traffic allocation between revisions.

This enables gradual deployments, canary releases, and rollback strategies.

# 🗁 Cloud Run Jobs

A Cloud Run job executes one or more container tasks and completes after the configured work finishes.

Unlike a service, a job does not need to maintain an HTTP endpoint.

Example workflow:

```mermaid
flowchart TD
    A["Job Execution Trigger"]
    A --> B["Cloud Run Job"]
    B --> C["Start Container Task"]
    C --> D["Process Data"]
    D --> E["Store Results"]
    E --> F["Task Completes"]
```

Jobs are suitable for workloads that have a defined beginning and end.

# 🗁 Cloud Run Worker Pools

Worker pools are intended for continuously running background workloads.

They are useful when a container needs to process messages, poll external systems, or execute work independently of HTTP requests.

Example:

```text
Cloud Run Worker Pool
│
├── Worker 1
├── Worker 2
└── Worker 3
     │
     ▼
Message Queue
     │
     ▼
Background Processing
```

Worker pools have different scaling and execution characteristics from request-driven services. Choose the deployment model according to workload requirements.

# 🗁 Cloud Run vs Compute Engine

| Feature | Cloud Run | Compute Engine |
|---|---|---|
| Infrastructure management | Fully managed | VM management required |
| Deployment | Container images | VM images and applications |
| Operating system control | Limited to container environment | Full guest OS control |
| Scaling | Managed automatic scaling | Manual or managed scaling |
| HTTP integration | Built-in service endpoint | Requires application and network configuration |
| Typical workload | APIs and containerized services | Custom servers and infrastructure workloads |
| Operational responsibility | Lower | Higher |

Cloud Run is generally preferable when an application can run as a container without requiring direct VM-level control.

Compute Engine is appropriate when the workload requires control over the operating system, custom infrastructure, or specialized VM configuration.

# 🗁 Cloud Run vs Cloud Functions

Cloud Run and Cloud Functions are both managed application execution platforms.

Cloud Run provides more direct control over container packaging and runtime configuration.

Cloud Functions provides a function-oriented programming model for event-driven application code.

| Feature | Cloud Run | Cloud Functions |
|---|---|---|
| Deployment model | Container image | Function source code or supported build deployment |
| Runtime control | Container-based | Managed runtime |
| Workload style | Services, jobs, worker pools | Event-driven functions and HTTP functions |
| Application structure | Full containerized application | Function entry point |
| Custom dependencies | Container-defined | Runtime and build configuration |

Cloud Functions is now part of the Cloud Run product family in the Google Cloud platform experience, but its function-oriented development model remains distinct.

# 🗁 Container Requirements

Cloud Run runs container images that follow its supported execution contract.

Important requirements include:

* The application must listen on the port provided through the `PORT` environment variable.
* The service must listen on an appropriate network interface, normally `0.0.0.0`.
* The container must start successfully within the configured startup limits.
* The application should handle incoming requests correctly.
* The container image must be available to Cloud Run.
* The application should handle termination and scaling events appropriately.

For HTTP services, Cloud Run routes incoming requests to the configured container port.

# 🗁 Creating a Sample Node.js Application

Create a project directory:

```bash
mkdir cloud-run-demo
cd cloud-run-demo
```

Initialize a Node.js project:

```bash
npm init -y
```

Install Express:

```bash
npm install express
```

Create `server.js`:

```javascript
const express = require("express");

const app = express();

const PORT = process.env.PORT || 8080;

app.get("/", (req, res) => {
  res.json({
    message: "Hello from Google Cloud Run",
    service: "cloud-run-demo"
  });
});

app.get("/health", (req, res) => {
  res.status(200).json({
    status: "healthy"
  });
});

app.listen(PORT, "0.0.0.0", () => {
  console.log(`Server listening on port ${PORT}`);
});
```

The application uses the `PORT` environment variable supplied by Cloud Run and listens on all network interfaces.

# 🗁 Creating a Dockerfile

Create a file named `Dockerfile`:

```dockerfile
FROM node:22-slim

WORKDIR /app

COPY package*.json ./

RUN npm ci --omit=dev

COPY server.js ./

ENV NODE_ENV=production

CMD ["node", "server.js"]
```

This Dockerfile:

1. Uses a Node.js base image.
2. Creates an application directory.
3. Copies dependency definitions.
4. Installs production dependencies.
5. Copies application code.
6. Configures the production environment.
7. Starts the application.

For reproducible production builds, use a lockfile and consider pinning the base image to a specific version or digest.

# 🗁 Building a Container Image

Enable required services:

```bash
gcloud services enable \
  run.googleapis.com \
  artifactregistry.googleapis.com \
  cloudbuild.googleapis.com
```

Set your project:

```bash
gcloud config set project YOUR_PROJECT_ID
```

Set a region:

```bash
gcloud config set run/region asia-south1
```

Create an Artifact Registry Docker repository:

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

Build the image:

```bash
docker build -t cloud-run-demo .
```

Tag the image:

```bash
docker tag cloud-run-demo \
  asia-south1-docker.pkg.dev/YOUR_PROJECT_ID/cloud-run-repo/cloud-run-demo:v1
```

Push the image:

```bash
docker push \
  asia-south1-docker.pkg.dev/YOUR_PROJECT_ID/cloud-run-repo/cloud-run-demo:v1
```

Replace `YOUR_PROJECT_ID` with the actual Google Cloud project ID.

# 🗁 Deploying to Cloud Run

Deploy the container image:

```bash
gcloud run deploy cloud-run-demo \
  --image=asia-south1-docker.pkg.dev/YOUR_PROJECT_ID/cloud-run-repo/cloud-run-demo:v1 \
  --region=asia-south1 \
  --port=8080 \
  --allow-unauthenticated
```

The `--allow-unauthenticated` option makes the service publicly accessible.

For private APIs and internal services, configure authentication instead.

After deployment, Cloud Run provides a service URL.

Open the service URL in a browser or use an HTTP client:

```bash
curl https://YOUR_CLOUD_RUN_SERVICE_URL/
```

Expected response:

```json
{
  "message": "Hello from Google Cloud Run",
  "service": "cloud-run-demo"
}
```

# 🗁 Deploying from Source Code

Cloud Run can also deploy applications directly from source code using Google Cloud build and deployment workflows.

Example:

```bash
gcloud run deploy cloud-run-demo \
  --source=. \
  --region=asia-south1 \
  --allow-unauthenticated
```

This workflow builds a container image from the source and deploys it.

Depending on the source and configuration, the build process uses Cloud Build and stores the resulting image in an appropriate Artifact Registry repository.

# 🗁 Cloud Run Revisions

Each deployment creates a new revision.

A revision is an immutable snapshot of the service's deployment configuration and container image.

List services:

```bash
gcloud run services list \
  --region=asia-south1
```

List revisions:

```bash
gcloud run revisions list \
  --service=cloud-run-demo \
  --region=asia-south1
```

Describe a revision:

```bash
gcloud run revisions describe REVISION_NAME \
  --region=asia-south1
```

Revisions help track deployments and support traffic management.

# 🗁 Traffic Splitting

Cloud Run supports routing traffic across multiple service revisions.

For example:

```text
Cloud Run Service
│
├── Revision v1: 90%
└── Revision v2: 10%
```

This is useful for canary deployments.

Example:

```bash
gcloud run services update-traffic cloud-run-demo \
  --region=asia-south1 \
  --to-revisions=REVISION_V1=90,REVISION_V2=10
```

Replace the revision names with actual deployed revision names.

Route all traffic to the latest ready revision:

```bash
gcloud run services update-traffic cloud-run-demo \
  --region=asia-south1 \
  --to-latest
```

Traffic splitting allows gradual release of new application versions while monitoring their behavior.

# 🗁 Environment Variables

Environment variables allow applications to receive configuration without hardcoding values.

Example:

```bash
gcloud run deploy cloud-run-demo \
  --image=IMAGE_URL \
  --region=asia-south1 \
  --set-env-vars=NODE_ENV=production,APP_NAME=cloud-run-demo
```

List service configuration:

```bash
gcloud run services describe cloud-run-demo \
  --region=asia-south1
```

Environment variables are suitable for ordinary application configuration.

Do not store sensitive credentials directly in ordinary environment-variable configuration when Secret Manager integration is more appropriate.

# 🗁 Managing Secrets

Google Secret Manager provides secure storage for application secrets.

Common examples include:

* Database passwords.
* API tokens.
* Third-party service credentials.
* Private application configuration.

Create a secret:

```bash
gcloud secrets create database-password \
  --replication-policy=automatic
```

Add a secret version:

```bash
printf '%s' 'YOUR_SECRET_VALUE' | \
  gcloud secrets versions add database-password \
  --data-file=-
```

Grant the Cloud Run runtime service account access to the secret:

```bash
gcloud secrets add-iam-policy-binding database-password \
  --member="serviceAccount:cloud-run-runtime@YOUR_PROJECT_ID.iam.gserviceaccount.com" \
  --role="roles/secretmanager.secretAccessor"
```

Configure the secret as an environment variable:

```bash
gcloud run deploy cloud-run-demo \
  --image=IMAGE_URL \
  --region=asia-south1 \
  --service-account=cloud-run-runtime@YOUR_PROJECT_ID.iam.gserviceaccount.com \
  --update-secrets=DB_PASSWORD=database-password:latest
```

The service account must exist, and the secret access permission must be granted.

For production workloads, consider referencing a specific secret version when predictable configuration and controlled rotation are required.

# 🗁 Autoscaling

Cloud Run automatically adjusts the number of container instances based on incoming workload and configured scaling limits.

A service may scale up when request volume increases and scale down when demand decreases.

```text
Incoming Requests
       │
       ▼
Cloud Run Autoscaler
       │
       ├── Low Demand
       │   └── Fewer Instances
       │
       ├── Medium Demand
       │   └── More Instances
       │
       └── High Demand
           └── Increased Instances
```

Cloud Run can scale services to zero instances when configured and supported by the service's settings.

Minimum instances can be configured to keep capacity available and reduce cold-start impact.

# 🗁 Configuring Minimum and Maximum Instances

Set a maximum instance count:

```bash
gcloud run services update cloud-run-demo \
  --region=asia-south1 \
  --max=10
```

Set a minimum instance count:

```bash
gcloud run services update cloud-run-demo \
  --region=asia-south1 \
  --min=1
```

Remove the configured minimum:

```bash
gcloud run services update cloud-run-demo \
  --region=asia-south1 \
  --min=0
```

Minimum and maximum instance settings help control capacity, availability, and cost.

# 🗁 Request Concurrency

Concurrency defines how many requests a single Cloud Run instance can process simultaneously.

For example:

```text
Maximum Concurrency: 80

Instance 1
├── Request 1
├── Request 2
├── Request 3
└── ... up to configured concurrency
```

Higher concurrency can improve resource utilization when the application supports parallel request processing.

Lower concurrency can be useful for CPU-intensive or memory-intensive applications.

Set concurrency:

```bash
gcloud run services update cloud-run-demo \
  --region=asia-south1 \
  --concurrency=40
```

Concurrency is a capacity-management parameter, not a guarantee that every request will be processed at the same speed.

# 🗁 CPU and Memory Configuration

Cloud Run allows you to configure CPU and memory resources for containers.

Example:

```bash
gcloud run services update cloud-run-demo \
  --region=asia-south1 \
  --cpu=2 \
  --memory=1Gi
```

The selected configuration must satisfy Cloud Run's supported CPU and memory combinations.

For production workloads, choose resource limits based on measured application behavior rather than arbitrary assumptions.

# 🗁 Request Timeout

A Cloud Run service has a configurable request timeout.

The timeout determines how long Cloud Run waits for a request to complete before returning a timeout response.

Example:

```bash
gcloud run services update cloud-run-demo \
  --region=asia-south1 \
  --timeout=300
```

Long-running workloads may be better suited to Cloud Run jobs or asynchronous processing instead of holding HTTP requests open for extended periods.

# 🗁 Authentication and Access Control

Cloud Run supports authenticated and unauthenticated access.

**Public access**

Public services can be invoked without Google Cloud identity authentication.

This is useful for public websites and APIs intended for general users.

**Authenticated access**

Private services require callers to present an accepted identity token with appropriate invocation permissions.

The `roles/run.invoker` role controls invocation permissions for Cloud Run services.

Grant invocation access:

```bash
gcloud run services add-iam-policy-binding cloud-run-demo \
  --region=asia-south1 \
  --member="serviceAccount:api-client@YOUR_PROJECT_ID.iam.gserviceaccount.com" \
  --role="roles/run.invoker"
```

For private services, omit `--allow-unauthenticated` during deployment.

An authorized client can obtain an identity token and invoke the service:

```bash
TOKEN=$(gcloud auth print-identity-token)

curl -H "Authorization: Bearer $TOKEN" \
  https://YOUR_CLOUD_RUN_SERVICE_URL/
```

The token's identity and audience must be valid for the target service.

# 🗁 Networking

Cloud Run supports different networking configurations.

Common networking capabilities include:

* Public HTTPS endpoints.
* Ingress restrictions.
* Direct VPC egress.
* VPC connectors for supported configurations.
* Access to private resources.
* Integration with load balancing and other Google Cloud services.

Cloud Run services can be configured to accept traffic from different sources.

Common ingress settings include:

* All.
* Internal.
* Internal and Cloud Load Balancing.

Example:

```bash
gcloud run services update cloud-run-demo \
  --region=asia-south1 \
  --ingress=internal
```

Ingress restrictions control how requests reach the service. They are separate from IAM authentication and authorization.

# 🗁 Connecting to Private Resources

Cloud Run applications may need to access private resources such as:

* Cloud SQL.
* Private APIs.
* Internal services.
* Private VPC endpoints.
* Other workloads inside a VPC network.

Direct VPC egress allows Cloud Run services to send traffic into a VPC network without requiring a Serverless VPC Access connector.

Example configuration:

```bash
gcloud run services update cloud-run-demo \
  --region=asia-south1 \
  --network=YOUR_VPC_NETWORK \
  --subnet=YOUR_SUBNET \
  --network-tags=cloud-run-egress
```

The selected subnet, region, network configuration, and firewall rules must support the intended connectivity.

# 🗁 Cloud Run and Cloud SQL

Cloud Run applications frequently use Cloud SQL as their relational database backend.

A typical architecture:

```mermaid
flowchart TD
    A["Client Application"]
    A --> B["Cloud Run Service"]
    B --> C["Cloud SQL Connector"]
    C --> D["Cloud SQL Database"]
    D --> E["Stored Application Data"]
```

Cloud Run can connect to Cloud SQL using supported connection methods.

The application should use a dedicated runtime service account with the necessary Cloud SQL permissions.

Database connection pooling and connection limits should be designed carefully because Cloud Run can create multiple instances.

# 🗁 Monitoring and Logging

Cloud Run integrates with Google Cloud observability services.

Important monitoring signals include:

* Request count.
* Request latency.
* HTTP response codes.
* Container instance count.
* CPU utilization.
* Memory utilization.
* Container startup time.
* Container errors.

View service details:

```bash
gcloud run services describe cloud-run-demo \
  --region=asia-south1
```

Read logs:

```bash
gcloud logging read \
  'resource.type="cloud_run_revision" AND resource.labels.service_name="cloud-run-demo"' \
  --limit=20
```

View logs in the Cloud Console through Cloud Logging.

Cloud Monitoring can be used to create dashboards and alerting policies.

# 🗁 Cloud Run Jobs: Basic Example

Cloud Run jobs are useful for batch tasks.

Create a job:

```bash
gcloud run jobs create data-processing-job \
  --image=IMAGE_URL \
  --region=asia-south1
```

Execute the job:

```bash
gcloud run jobs execute data-processing-job \
  --region=asia-south1
```

List jobs:

```bash
gcloud run jobs list \
  --region=asia-south1
```

Describe a job:

```bash
gcloud run jobs describe data-processing-job \
  --region=asia-south1
```

Delete a job:

```bash
gcloud run jobs delete data-processing-job \
  --region=asia-south1
```

Jobs can be configured with task counts, parallelism, retries, and execution time limits.

# 🗁 Cloud Run Security Best Practices

**Use dedicated runtime service accounts**

Avoid assigning broad project permissions to application workloads.

**Apply least privilege**

Grant only the permissions needed to access Google Cloud resources.

**Use Secret Manager**

Store sensitive configuration in a dedicated secrets-management service.

**Restrict ingress**

Limit access to the service according to its exposure requirements.

**Require authentication for private services**

Use IAM-based invocation permissions where appropriate.

**Use trusted container images**

Build and deploy images from controlled sources.

**Scan container images**

Integrate vulnerability scanning into the image build and release process.

**Keep dependencies updated**

Regularly update application libraries and base images.

**Avoid hardcoded credentials**

Do not commit passwords, private keys, or tokens into source code or container images.

**Use structured logging**

Include useful context in application logs without exposing sensitive information.

**Apply resource limits**

Configure suitable CPU, memory, concurrency, and scaling boundaries.

# 🗁 Cost Optimization

Cloud Run pricing depends on execution model, resource configuration, request processing, and selected billing settings.

Cost optimization practices include:

* Use appropriate CPU and memory allocations.
* Set sensible maximum instance counts.
* Allow scale-to-zero when suitable.
* Configure concurrency based on workload behavior.
* Avoid unnecessarily high minimum instance counts.
* Optimize container startup time.
* Use asynchronous processing for suitable workloads.
* Monitor request volume and resource consumption.

For exact current pricing, review the official pricing documentation.

[Cloud Run Pricing](https://cloud.google.com/run/pricing)

# 🗁 Practical Lab: Deploy a Node.js API

In this lab, you will build a small Node.js API, package it into a container, and deploy it to Cloud Run.

**Requirements**

* Google Cloud project.
* Google Cloud CLI.
* Docker.
* Node.js and npm.
* Artifact Registry API enabled.
* Cloud Run API enabled.
* Cloud Build API enabled.
* Appropriate IAM permissions.

**Step 1: Create a project directory**

```bash
mkdir cloud-run-lab
cd cloud-run-lab
```

**Step 2: Initialize the application**

```bash
npm init -y
npm install express
```

**Step 3: Create the application**

Create `server.js`:

```javascript
const express = require("express");

const app = express();

const PORT = process.env.PORT || 8080;

app.get("/", (req, res) => {
  res.json({
    message: "Cloud Run deployment successful"
  });
});

app.get("/api/status", (req, res) => {
  res.json({
    status: "running",
    platform: "Google Cloud Run"
  });
});

app.listen(PORT, "0.0.0.0", () => {
  console.log(`Listening on port ${PORT}`);
});
```

**Step 4: Create a Dockerfile**

```dockerfile
FROM node:22-slim

WORKDIR /app

COPY package*.json ./

RUN npm ci --omit=dev

COPY server.js ./

ENV NODE_ENV=production

CMD ["node", "server.js"]
```

**Step 5: Configure the Google Cloud project**

```bash
gcloud config set project YOUR_PROJECT_ID
gcloud config set run/region asia-south1
```

**Step 6: Enable required APIs**

```bash
gcloud services enable \
  run.googleapis.com \
  artifactregistry.googleapis.com \
  cloudbuild.googleapis.com
```

**Step 7: Create an Artifact Registry repository**

```bash
gcloud artifacts repositories create cloud-run-lab \
  --repository-format=docker \
  --location=asia-south1
```

**Step 8: Configure Docker authentication**

```bash
gcloud auth configure-docker asia-south1-docker.pkg.dev
```

**Step 9: Build the container image**

```bash
docker build -t cloud-run-lab .
```

**Step 10: Tag the image**

```bash
docker tag cloud-run-lab \
  asia-south1-docker.pkg.dev/YOUR_PROJECT_ID/cloud-run-lab/cloud-run-lab:v1
```

**Step 11: Push the image**

```bash
docker push \
  asia-south1-docker.pkg.dev/YOUR_PROJECT_ID/cloud-run-lab/cloud-run-lab:v1
```

**Step 12: Deploy the application**

```bash
gcloud run deploy cloud-run-lab \
  --image=asia-south1-docker.pkg.dev/YOUR_PROJECT_ID/cloud-run-lab/cloud-run-lab:v1 \
  --region=asia-south1 \
  --port=8080 \
  --allow-unauthenticated
```

**Step 13: Test the application**

Open the generated service URL or use:

```bash
curl https://YOUR_CLOUD_RUN_SERVICE_URL/
```

Test the API endpoint:

```bash
curl https://YOUR_CLOUD_RUN_SERVICE_URL/api/status
```

**Step 14: Inspect the deployment**

```bash
gcloud run services describe cloud-run-lab \
  --region=asia-south1
```

**Step 15: View application logs**

```bash
gcloud logging read \
  'resource.type="cloud_run_revision" AND resource.labels.service_name="cloud-run-lab"' \
  --limit=20
```

**Step 16: Clean up**

Delete the Cloud Run service:

```bash
gcloud run services delete cloud-run-lab \
  --region=asia-south1
```

Delete the Artifact Registry repository:

```bash
gcloud artifacts repositories delete cloud-run-lab \
  --location=asia-south1
```

**Expected Result**

You should have:

* Created a Node.js application.
* Packaged the application into a Docker image.
* Uploaded the image to Artifact Registry.
* Deployed the application to Cloud Run.
* Tested HTTP endpoints.
* Inspected application logs.
* Removed the deployed resources.

# 🗁 Troubleshooting Common Cloud Run Issues

| Problem | Possible Cause | Solution |
|---|---|---|
| Container fails to start | Application startup error | Inspect container logs |
| Container does not listen correctly | Incorrect port or network binding | Use `PORT` and listen on `0.0.0.0` |
| Deployment fails | Image unavailable or invalid | Verify the image reference and permissions |
| Permission denied | Missing IAM permissions | Review deployment and runtime service accounts |
| Service returns 403 | Authentication or IAM configuration | Verify invoker permissions and identity token |
| Service returns 404 | Incorrect route or application endpoint | Check application routing |
| Service returns 500 | Application runtime error | Inspect structured logs and dependencies |
| Database connection fails | Network or database authentication issue | Verify connectivity and IAM permissions |
| High latency | Cold starts or resource constraints | Review startup time, minimum instances, and resources |
| Excessive scaling | High request volume or unsuitable concurrency | Review workload metrics and scaling configuration |
| Secret access fails | Missing Secret Manager permission | Grant the runtime service account secret access |
| Image push fails | Registry authentication or permission issue | Verify Docker authentication and repository IAM |

# 🗁 Knowledge Check

1. What is Google Cloud Run?
2. What is the difference between a Cloud Run service and a Cloud Run job?
3. What is a Cloud Run worker pool?
4. Why does Cloud Run use container images?
5. What is a Cloud Run revision?
6. How does traffic splitting support canary deployments?
7. What is request concurrency?
8. How does Cloud Run autoscaling work?
9. What is the purpose of the `PORT` environment variable?
10. How can a private Cloud Run service be protected?
11. Why should applications use Secret Manager?
12. What is the difference between Cloud Run and Compute Engine?
13. How can Cloud Run access private VPC resources?
14. How can Cloud Run applications be monitored?

# 🗁 Official Documentation

* [Cloud Run Documentation](https://cloud.google.com/run/docs)
* [Cloud Run Services](https://cloud.google.com/run/docs/overview/what-is-cloud-run)
* [Deploying Containers](https://cloud.google.com/run/docs/deploying)
* [Deploying from Source Code](https://cloud.google.com/run/docs/deploying-source-code)
* [Cloud Run Jobs](https://cloud.google.com/run/docs/create-jobs)
* [Cloud Run Worker Pools](https://cloud.google.com/run/docs/overview/what-is-cloud-run)
* [Autoscaling](https://cloud.google.com/run/docs/about-instance-autoscaling)
* [Configuring Concurrency](https://cloud.google.com/run/docs/about-concurrency)
* [Authentication](https://cloud.google.com/run/docs/authenticating/overview)
* [Networking](https://cloud.google.com/run/docs/configuring/connecting-vpc)
* [Cloud Run Logging](https://cloud.google.com/run/docs/logging)
* [Cloud Run Pricing](https://cloud.google.com/run/pricing)
