# AWS Lambda

AWS Lambda is a serverless, event-driven compute service that runs application code without requiring users to provision, manage, or maintain servers. You upload your code, configure its runtime and execution settings, and Lambda executes it in response to events.

Lambda automatically manages the underlying compute infrastructure, including server provisioning, operating system maintenance, capacity management, and scaling.

Lambda is commonly used to build APIs, process files, consume messages, automate infrastructure tasks, execute scheduled jobs, and implement event-driven architectures.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* What AWS Lambda is and how serverless computing works.
* Lambda functions, handlers, runtimes, and execution environments.
* Lambda invocation models and event sources.
* Function configuration, memory, timeout, and ephemeral storage.
* IAM execution roles and resource-based permissions.
* Environment variables, layers, and deployment packages.
* Synchronous and asynchronous invocation.
* Lambda concurrency, scaling, and throttling.
* Versions, aliases, and deployment strategies.
* Monitoring, logging, and troubleshooting.
* Lambda networking, security, and cost optimization.
* Deploying and managing Lambda functions through the AWS Console and CLI.

# 🗁 Serverless Computing Fundamentals

### 🖆 What Is Serverless Computing?

Serverless computing is a cloud execution model in which the cloud provider manages the infrastructure required to run application code.

The term *serverless* does not mean that servers do not exist. It means developers do not directly provision or manage those servers.

In a traditional deployment, developers or infrastructure teams manage:

* Virtual machines or physical servers.
* Operating system updates.
* Runtime installation.
* Server capacity.
* Scaling configuration.
* Infrastructure availability.

With Lambda, AWS manages these infrastructure responsibilities.

Developers primarily focus on application code, configuration, permissions, and event processing.

### 🖆 Traditional Computing vs Serverless Computing

| Area | Traditional EC2 | AWS Lambda |
|---|---|---|
| Infrastructure | Manage instances | AWS manages infrastructure |
| Scaling | Configure scaling | Automatic scaling |
| Runtime | Configure manually | Select supported runtime |
| Availability | Design and maintain | Managed execution infrastructure |
| Billing | Instance-based usage | Requests and execution duration |
| Maintenance | Instance maintenance | Infrastructure maintenance handled by AWS |
| Execution | Long-running processes supported | Event-driven function execution |
| Control | Greater OS-level control | Less infrastructure-level control |

### 🖆 Serverless Architecture

A serverless application commonly combines multiple managed services.

For example:

1. A client uploads a file to Amazon S3.
2. S3 generates an object-created event.
3. The event invokes a Lambda function.
4. Lambda processes the file.
5. The result is stored in another S3 bucket or database.

```mermaid
flowchart TD
    A[Client] --> B[Amazon S3]
    B -->|Object Created Event| C[AWS Lambda]
    C --> D[Process File]
    D --> E[Amazon DynamoDB]
    D --> F[Amazon S3 Output Bucket]
    C --> G[Amazon CloudWatch Logs]
```

### 🖆 Benefits of Serverless Computing

**Reduced infrastructure management**

AWS manages the underlying execution infrastructure.

**Automatic scaling**

Lambda can increase or decrease execution capacity according to incoming workloads.

**Pay-per-use pricing**

You are generally charged for requests and compute duration rather than maintaining an always-running application server.

**Event-driven execution**

Functions can respond to events from AWS services, applications, and external systems.

**Integration with AWS services**

Lambda integrates with services such as S3, API Gateway, DynamoDB, EventBridge, SQS, and SNS.

### 🖆 Limitations of Serverless Computing

Serverless architectures also introduce engineering considerations:

* Execution timeout limits.
* Cold-start latency.
* Execution environment reuse.
* Concurrency quotas.
* Stateless execution design.
* Distributed-system debugging complexity.
* Runtime and package compatibility.
* Dependency on cloud-provider services.

Lambda is not automatically the best choice for every workload. Long-running applications, specialized operating-system requirements, and workloads requiring persistent processes may be better suited to containers or virtual machines.

# 🗁 AWS Lambda Architecture

### 🖆 What Is AWS Lambda?

AWS Lambda is a fully managed compute service that executes functions in response to events.

A Lambda function consists of application code and configuration that determine how the code executes.

A function typically contains:

* Function name.
* Runtime.
* Handler.
* Deployment package.
* Execution role.
* Memory allocation.
* Timeout configuration.
* Environment variables.
* Networking configuration.
* Concurrency settings.

### 🖆 Lambda Execution Flow

The following diagram illustrates a typical Lambda execution lifecycle.

```mermaid
flowchart TD
    A[Event Source] --> B[Invoke Lambda]
    B --> C{Execution Environment Available?}
    C -->|Yes| D[Reuse Environment]
    C -->|No| E[Initialize Environment]
    E --> F[Load Runtime and Code]
    D --> G[Execute Handler]
    F --> G
    G --> H[Return Result or Complete Processing]
    H --> I[Environment May Be Reused]
```

The execution process generally involves:

1. An event source invokes the function.
2. Lambda selects or creates an execution environment.
3. The runtime initializes the function.
4. Lambda invokes the configured handler.
5. The handler processes the event.
6. The execution completes and produces a result or error.
7. Lambda may reuse the environment for subsequent invocations.

### 🖆 Lambda Function

A Lambda function is the primary unit of deployment and execution.

For example, a Node.js Lambda function might process an HTTP request:

```javascript
export const handler = async (event) => {
    return {
        statusCode: 200,
        headers: {
            "content-type": "application/json"
        },
        body: JSON.stringify({
            message: "Hello from AWS Lambda"
        })
    };
};
```

The function exports a handler that Lambda invokes when the function receives an event.

### 🖆 Lambda Runtime

A runtime provides the execution environment needed to run function code.

Common runtime families include:

* Node.js.
* Python.
* Java.
* .NET.
* Ruby.
* Go.
* Custom runtimes.

Runtime availability and supported versions change over time. Select a currently supported runtime when creating a production function.

### 🖆 Lambda Handler

A handler is the entry point Lambda invokes when processing an event.

For example, in Node.js:

```javascript
export const handler = async (event, context) => {
    console.log("Received event:", event);

    return {
        statusCode: 200,
        body: "Function executed successfully"
    };
};
```

The handler receives two primary arguments:

| Argument | Description |
|---|---|
| `event` | Input data supplied by the invocation source |
| `context` | Runtime information about the current invocation |

The `context` object provides information such as:

* Function name.
* Function version.
* AWS request ID.
* Remaining execution time.
* Memory limit.

### 🖆 Event Object

The event object contains the input passed to the function.

Its structure depends on the invocation source.

An API Gateway event may contain HTTP request information:

```json
{
  "httpMethod": "GET",
  "path": "/users",
  "headers": {
    "accept": "application/json"
  },
  "queryStringParameters": {
    "page": "1"
  }
}
```

An S3 event may contain information about an uploaded object:

```json
{
  "Records": [
    {
      "eventSource": "aws:s3",
      "eventName": "ObjectCreated:Put",
      "s3": {
        "bucket": {
          "name": "application-uploads"
        },
        "object": {
          "key": "documents/report.pdf"
        }
      }
    }
  ]
}
```

The function must interpret the event according to the source-specific event schema.

### 🖆 Context Object

The context object provides runtime metadata.

Example:

```javascript
export const handler = async (event, context) => {
    console.log("Function:", context.functionName);
    console.log("Version:", context.functionVersion);
    console.log("Request ID:", context.awsRequestId);

    console.log(
        "Remaining time:",
        context.getRemainingTimeInMillis()
    );

    return {
        statusCode: 200,
        body: "Execution completed"
    };
};
```

Use the remaining execution time to avoid starting operations that cannot finish before the function timeout.

# 🗁 Lambda Invocation Models

Lambda supports different invocation models depending on how the function is called and how the caller handles its result.

### 🖆 Synchronous Invocation

In synchronous invocation, the caller waits for the function to complete and receives its response.

Typical examples include:

* API Gateway invoking Lambda.
* An application invoking Lambda through the AWS SDK.
* Direct invocation from the AWS Console.

```mermaid
sequenceDiagram
    participant C as Client
    participant L as Lambda
    participant F as Function

    C->>L: Invoke Function
    L->>F: Execute Handler
    F-->>L: Return Result
    L-->>C: Response
```

Example AWS CLI invocation:

```bash
aws lambda invoke \
  --function-name hello-world \
  --payload '{"name":"Muhammad"}' \
  --cli-binary-format raw-in-base64-out \
  response.json
```

The response is written to `response.json`.

Synchronous invocation generally returns the function result or function error directly to the caller. Lambda does not automatically retry a failed synchronous invocation from the caller's perspective; the caller or integrating service determines retry behavior.

### 🖆 Asynchronous Invocation

In asynchronous invocation, Lambda accepts the event, places it in an internal queue, and returns a response indicating that the event was accepted.

The function executes later.

Typical examples include:

* S3 object-created notifications.
* SNS notifications.
* EventBridge events.

```mermaid
flowchart TD
    A[Event Source] --> B[Lambda Invoke]
    B --> C[Internal Event Queue]
    C --> D[Execute Function]
    D --> E{Execution Successful?}
    E -->|Yes| F[Complete]
    E -->|No| G[Retry According to Configuration]
    G --> H{Retry Available?}
    H -->|Yes| D
    H -->|No| I[Failure Destination or Discard]
```

Example:

```bash
aws lambda invoke \
  --function-name process-order \
  --invocation-type Event \
  --payload '{"orderId":"ORD-1001"}' \
  --cli-binary-format raw-in-base64-out \
  response.json
```

The asynchronous invocation response indicates acceptance rather than completion of the function.

Asynchronous processing can involve retries and duplicate delivery. Functions should be designed to handle duplicate events safely.

### 🖆 Poll-Based Invocation

For some event sources, Lambda polls an event source and retrieves records to process.

Examples include:

* Amazon SQS.
* Amazon Kinesis Data Streams.
* Amazon DynamoDB Streams.
* Amazon MSK.

Lambda uses an event source mapping to coordinate polling and invocation.

```mermaid
flowchart LR
    A[Event Source] --> B[Lambda Event Source Mapping]
    B --> C[Retrieve Records]
    C --> D[Invoke Lambda]
    D --> E[Process Batch]
    E --> F[Successful Processing]
```

The behavior of retries, checkpoints, and batch failure handling depends on the event source.

For SQS, Lambda receives messages in batches and deletes successfully processed messages according to the integration's processing behavior.

For Kinesis and DynamoDB Streams, Lambda maintains checkpoints and processes records according to shard ordering and event source mapping configuration.

### 🖆 Invocation Model Comparison

| Model | Caller Waits? | Typical Sources |
|---|---|---|
| Synchronous | Yes | API Gateway, SDK |
| Asynchronous | No | S3, SNS, EventBridge |
| Poll-based | Depends on event source integration | SQS, Kinesis, DynamoDB Streams |

# 🗁 Creating Lambda Functions

### 🖆 Creating a Function Through AWS Console

Follow these steps:

1. Sign in to the AWS Management Console.
2. Open the AWS Lambda service.
3. Select **Create function**.
4. Choose **Author from scratch**.
5. Enter a function name.
6. Select a supported runtime.
7. Choose an execution role.
8. Configure the function.
9. Select **Create function**.
10. Open the code editor.
11. Add the handler implementation.
12. Deploy the code.
13. Configure a test event.
14. Invoke the function and inspect the result.

### 🖆 Function Configuration

Important configuration options include:

| Configuration | Description |
|---|---|
| Function name | Unique name within the AWS account and Region |
| Runtime | Language runtime |
| Architecture | x86_64 or arm64 |
| Execution role | IAM role assumed by Lambda |
| Memory | Allocated memory |
| Timeout | Maximum execution duration |
| Environment variables | Runtime configuration values |
| Ephemeral storage | Temporary `/tmp` storage |
| VPC configuration | Network connectivity configuration |
| Layers | Shared dependencies and runtime components |

### 🖆 Lambda Function Naming

Use descriptive names that indicate the application's responsibility.

Examples:

```text
create-user
process-payment
resize-image
send-notification
generate-report
sync-customer-data
```

For larger environments, use consistent naming conventions:

```text
<application>-<environment>-<purpose>
```

Example:

```text
commerce-production-process-order
```

# 🗁 Lambda Deployment Packages

### 🖆 What Is a Deployment Package?

A deployment package contains the code and dependencies required by a Lambda function.

Lambda supports two primary deployment package types:

* .zip archive.
* Container image.

### 🖆 ZIP Deployment Package

A ZIP deployment package contains the function code and any required dependencies.

Example structure:

```text
process-order/
├── index.mjs
├── package.json
└── node_modules/
    ├── dependency-a/
    └── dependency-b/
```

Create a ZIP archive:

```bash
zip -r function.zip index.mjs package.json node_modules
```

Upload it through the AWS CLI:

```bash
aws lambda update-function-code \
  --function-name process-order \
  --zip-file fileb://function.zip
```

The ZIP deployment package has service-specific size limits. Large dependency sets may require layers or container-image deployment.

### 🖆 Container Image Deployment

Lambda can execute functions packaged as container images stored in Amazon Elastic Container Registry (ECR).

A container image is useful when:

* The application has large dependencies.
* You need custom operating-system libraries.
* You want a container-based build workflow.
* You need more control over the runtime environment.

Example Dockerfile:

```dockerfile
FROM public.ecr.aws/lambda/nodejs:22

COPY package*.json ${LAMBDA_TASK_ROOT}/

RUN npm install

COPY index.mjs ${LAMBDA_TASK_ROOT}/

CMD ["index.handler"]
```

Build the image:

```bash
docker build -t process-order .
```

Tag and push the image to an ECR repository, then create or update the Lambda function to use that image.

Lambda container images must follow Lambda's container image requirements. They are not arbitrary long-running containers.

### 🖆 ZIP vs Container Image

| Feature | ZIP Package | Container Image |
|---|---|---|
| Packaging | ZIP archive | OCI-compatible image |
| Dependencies | Bundled or provided through layers | Included in image |
| Build workflow | ZIP and upload | Docker build and ECR |
| Custom OS libraries | More limited | Greater control |
| Maximum uncompressed deployment size | 250 MB | 10 GB |
| Best suited for | Typical function deployments | Large or customized dependencies |

# 🗁 Lambda Execution Environment

### 🖆 What Is an Execution Environment?

An execution environment provides the isolated runtime environment in which a Lambda function executes.

It contains:

* Operating system environment managed by AWS.
* Language runtime.
* Function code.
* Configured environment variables.
* Available memory and temporary storage.
* Runtime process and initialization state.

Lambda may reuse an execution environment for multiple invocations.

However, reuse is not guaranteed.

### 🖆 Initialization Phase

During initialization, Lambda prepares the execution environment.

This may include:

* Starting the runtime.
* Loading function code.
* Importing dependencies.
* Running initialization code outside the handler.
* Establishing reusable connections.

Example:

```javascript
import { DynamoDBClient } from "@aws-sdk/client-dynamodb";

const dynamodb = new DynamoDBClient({
    region: process.env.AWS_REGION
});

export const handler = async (event) => {
    // Reuse the client across invocations
    // when Lambda reuses this environment.

    return {
        statusCode: 200,
        body: "Processed"
    };
};
```

Initializing reusable clients outside the handler can reduce repeated initialization work.

### 🖆 Invocation Phase

During invocation, Lambda executes the handler using the incoming event.

The function should:

1. Validate the input.
2. Process the event.
3. Handle expected errors.
4. Return a result when required.
5. Release invocation-specific resources.

### 🖆 Execution Environment Reuse

Lambda may keep an execution environment available after an invocation.

Reusable resources can include:

* Database clients.
* SDK clients.
* Configuration objects.
* Connection pools.
* Cached read-only data.

Do not rely on in-memory state for durable application data. Another invocation may execute in a different environment.

### 🖆 Cold Starts

A cold start occurs when Lambda needs to initialize a new execution environment before executing the handler.

Cold starts can include:

* Environment provisioning.
* Runtime initialization.
* Code loading.
* Dependency initialization.

A warm invocation can reuse an existing environment and may have lower initialization overhead.

Factors influencing cold-start duration include:

* Runtime.
* Package size.
* Dependency count.
* Initialization code.
* Memory configuration.
* VPC networking configuration.
* Application initialization behavior.

### 🖆 Reducing Cold-Start Latency

Common optimization techniques include:

* Keep deployment packages small.
* Reduce unnecessary dependencies.
* Initialize reusable clients outside the handler.
* Avoid expensive initialization operations.
* Use suitable memory allocation.
* Consider provisioned concurrency for latency-sensitive functions.
* Evaluate supported runtimes and architecture choices.

### 🖆 Provisioned Concurrency

Provisioned concurrency keeps a configured number of execution environments initialized and ready to handle invocations.

It is useful for:

* Latency-sensitive APIs.
* Interactive applications.
* Predictable traffic patterns.
* Workloads with strict response-time requirements.

Provisioned concurrency incurs additional charges and should be sized according to expected demand.

### 🖆 SnapStart

Lambda SnapStart is a feature that can reduce initialization latency for supported runtimes and configurations.

It creates a snapshot of an initialized execution environment and uses that snapshot to accelerate environment startup.

It is particularly associated with supported Java runtimes.

SnapStart has runtime and configuration eligibility requirements. Check the current AWS documentation before designing a deployment around it.

# 🗁 Lambda Memory, Timeout, and Storage

### 🖆 Memory Configuration

Lambda memory determines the memory allocated to a function.

You can configure memory from 128 MB up to 10,240 MB.

CPU allocation increases proportionally with configured memory.

Higher memory can improve performance for CPU-intensive workloads.

Example:

```bash
aws lambda update-function-configuration \
  --function-name process-order \
  --memory-size 1024
```

### 🖆 Memory Optimization

Consider this example:

| Memory | Execution Duration | Relative Consideration |
|---|---:|---|
| 128 MB | 2.5 seconds | Lower allocation |
| 512 MB | 1.2 seconds | More CPU capacity |
| 1024 MB | 0.6 seconds | Higher CPU capacity |
| 2048 MB | 0.4 seconds | Potentially faster execution |

These figures are illustrative, not guaranteed benchmarks.

The optimal memory setting depends on the workload.

Measure both execution duration and cost rather than assuming the smallest memory allocation is always cheapest.

### 🖆 Timeout Configuration

Timeout defines the maximum time Lambda allows a function invocation to execute.

Lambda supports a configurable timeout from 1 second to 900 seconds.

Example:

```bash
aws lambda update-function-configuration \
  --function-name process-order \
  --timeout 60
```

A function that exceeds its configured timeout is terminated.

Choose timeouts based on expected processing duration and the timeout limits of upstream and downstream services.

### 🖆 Ephemeral Storage

Lambda provides temporary storage under:

```text
/tmp
```

The default ephemeral storage allocation is 512 MB. It can be configured up to 10,240 MB.

Example:

```bash
aws lambda update-function-configuration \
  --function-name process-order \
  --ephemeral-storage '{"Size":2048}'
```

Temporary storage is useful for:

* File conversion.
* Image processing.
* Temporary downloads.
* Compression and extraction.
* Intermediate processing results.

The contents of `/tmp` may survive environment reuse, but must not be treated as durable storage.

# 🗁 IAM Permissions for Lambda

### 🖆 Lambda Execution Role

A Lambda execution role is an IAM role assumed by the Lambda service when executing the function.

It determines which AWS resources the function can access.

For example, a function that reads from S3 requires appropriate S3 permissions.

A function that writes to DynamoDB requires appropriate DynamoDB permissions.

### 🖆 Execution Role Architecture

```mermaid
flowchart TD
    A[Lambda Function] --> B[Assume Execution Role]
    B --> C[IAM Permissions]
    C --> D[Amazon S3]
    C --> E[Amazon DynamoDB]
    C --> F[Amazon CloudWatch Logs]
```

### 🖆 Trust Policy

The execution role must trust the Lambda service.

Example trust policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "lambda.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

### 🖆 Example S3 Permission Policy

The following policy allows a function to read objects from a specific bucket:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject"
      ],
      "Resource": "arn:aws:s3:::application-uploads/*"
    }
  ]
}
```

Attach this policy to the Lambda execution role.

### 🖆 Resource-Based Policy

A resource-based policy controls which principals or services are allowed to invoke a Lambda function.

For example, API Gateway or S3 may require permission to invoke a function.

Add an invocation permission:

```bash
aws lambda add-permission \
  --function-name process-order \
  --statement-id AllowApiGatewayInvoke \
  --action lambda:InvokeFunction \
  --principal apigateway.amazonaws.com \
  --source-arn "arn:aws:execute-api:REGION:ACCOUNT_ID:API_ID/*/*/*"
```

Replace the example ARN components with actual values.

### 🖆 Execution Role vs Resource-Based Policy

| Feature | Execution Role | Resource-Based Policy |
|---|---|---|
| Controls | What the function can access | Who can access the function |
| Used by | Lambda execution environment | Invoking principals and services |
| Example | Read from S3 | Allow API Gateway to invoke |
| IAM mechanism | Role permissions | Function resource policy |

### 🖆 Least Privilege

Apply the principle of least privilege.

Recommended practices:

* Grant only required actions.
* Restrict resources to specific ARNs.
* Avoid broad wildcard permissions.
* Separate roles between environments.
* Review permissions regularly.
* Use IAM Access Analyzer where appropriate.
* Do not store AWS credentials inside function code.

# 🗁 Lambda Environment Variables

### 🖆 What Are Environment Variables?

Environment variables provide configuration values to a Lambda function without hardcoding them in the application.

Common examples include:

* Database endpoint.
* Application environment.
* Feature flags.
* API endpoint.
* Bucket name.
* Application configuration.

Example:

```javascript
export const handler = async () => {
    const environment = process.env.APP_ENV;
    const bucket = process.env.BUCKET_NAME;

    return {
        statusCode: 200,
        body: JSON.stringify({
            environment,
            bucket
        })
    };
};
```

### 🖆 Configuring Environment Variables

Example CLI command:

```bash
aws lambda update-function-configuration \
  --function-name process-order \
  --environment 'Variables={APP_ENV=production,BUCKET_NAME=application-uploads}'
```

Environment variables are version-specific configuration.

When publishing a function version, its environment configuration is included in that published version.

### 🖆 Managing Sensitive Values

Avoid placing plain-text passwords, API keys, and long-lived credentials in environment variables.

For sensitive configuration, use:

* AWS Secrets Manager.
* AWS Systems Manager Parameter Store.
* AWS KMS for encryption-related requirements.

The Lambda execution role should have permission to retrieve only the required secrets.

# 🗁 Lambda Layers

### 🖆 What Is a Lambda Layer?

A Lambda layer is a ZIP archive containing additional code, libraries, or other dependencies that can be shared by multiple Lambda functions.

Layers help separate application code from shared dependencies.

Examples:

* Common Node.js libraries.
* Python packages.
* Shared utility modules.
* Custom runtime components.
* Monitoring agents.

### 🖆 Layer Architecture

```mermaid
flowchart TD
    A[Lambda Function A] --> D[Shared Layer]
    B[Lambda Function B] --> D
    C[Lambda Function C] --> D
    D --> E[Shared Dependencies]
```

### 🖆 Creating a Node.js Layer

Example directory structure:

```text
nodejs/
└── node_modules/
    └── shared-library/
        ├── package.json
        └── index.js
```

Create the ZIP archive:

```bash
zip -r shared-layer.zip nodejs
```

Publish the layer:

```bash
aws lambda publish-layer-version \
  --layer-name shared-node-library \
  --zip-file fileb://shared-layer.zip \
  --compatible-runtimes nodejs22.x
```

Use a runtime identifier supported by Lambda at deployment time.

### 🖆 Attaching a Layer

Attach the published layer to a function:

```bash
aws lambda update-function-configuration \
  --function-name process-order \
  --layers LAYER_VERSION_ARN
```

A function can use multiple layers, subject to Lambda's current limits.

### 🖆 Lambda Layers vs Deployment Packages

| Feature | Deployment Package | Layer |
|---|---|---|
| Contains | Function code and dependencies | Shared dependencies or runtime files |
| Reuse | Usually function-specific | Reusable across functions |
| Versioning | Function versions | Layer versions |
| Deployment | Deploy with function | Publish and attach separately |

# 🗁 Lambda Concurrency and Scaling

### 🖆 What Is Concurrency?

Concurrency is the number of function invocations executing at the same time.

For example, if 20 invocations are running simultaneously, the function is using 20 concurrent executions.

Lambda automatically scales execution environments according to incoming demand, subject to account and function limits.

### 🖆 Concurrency Example

```mermaid
flowchart TD
    A[Incoming Requests] --> B[AWS Lambda]
    B --> C[Execution Environment 1]
    B --> D[Execution Environment 2]
    B --> E[Execution Environment 3]
    B --> F[Execution Environment N]
```

### 🖆 Concurrent Executions

A function's concurrent execution count can be estimated as:

\[
Concurrency = RequestsPerSecond \times AverageDurationSeconds
\]

For example:

* Requests per second: 100.
* Average execution duration: 0.5 seconds.

\[
Concurrency = 100 \times 0.5 = 50
\]

The workload requires approximately 50 concurrent executions under those assumptions.

This is an estimate, not a guarantee of capacity.

### 🖆 Account Concurrency

AWS provides an account-level concurrent execution quota per Region.

The default quota is commonly 1,000 concurrent executions per account per Region, but quotas can vary and may be increased.

Some concurrency capacity is reserved for functions without explicit reserved concurrency, according to the account's configured quota and AWS allocation rules.

### 🖆 Reserved Concurrency

Reserved concurrency sets a concurrency limit for a function and reserves that amount from the account's available concurrency pool.

It provides:

* A concurrency ceiling for a function.
* Capacity reservation for that function.
* Protection for other workloads from uncontrolled consumption.

Example:

```bash
aws lambda put-function-concurrency \
  --function-name process-order \
  --reserved-concurrent-executions 100
```

### 🖆 Provisioned Concurrency

Provisioned concurrency keeps a specified number of execution environments initialized and ready.

It is designed primarily to reduce initialization latency.

It is not the same as reserved concurrency.

| Feature | Reserved Concurrency | Provisioned Concurrency |
|---|---|---|
| Reserves capacity | Yes | Uses allocated concurrency capacity |
| Limits maximum concurrency | Yes | Does not independently replace concurrency limits |
| Pre-initializes environments | No | Yes |
| Primary purpose | Capacity control and isolation | Latency reduction |

### 🖆 Throttling

Throttling occurs when Lambda cannot accept additional executions because a concurrency limit or service quota has been reached.

The behavior depends on the invocation model:

* Synchronous callers may receive a throttling error.
* Asynchronous events may be retried according to asynchronous invocation behavior.
* Poll-based event sources may reduce polling or retry according to their integration settings.

Monitor throttling metrics and configure appropriate retry and failure handling.

# 🗁 Lambda Versions and Aliases

### 🖆 Lambda Versions

A Lambda version is an immutable snapshot of function code and qualifying configuration.

When you publish a version, Lambda creates a numbered version.

For example:

```text
$LATEST
1
2
3
```

`$LATEST` is the mutable working version.

Published versions are immutable.

### 🖆 Publishing a Version

Publish a function version:

```bash
aws lambda publish-version \
  --function-name process-order
```

Lambda returns information about the published version.

### 🖆 Lambda Aliases

An alias is a named pointer to a function version.

Examples:

```text
development -> version 1
staging     -> version 2
production  -> version 3
```

Create an alias:

```bash
aws lambda create-alias \
  --function-name process-order \
  --name production \
  --function-version 3
```

Invoke the alias:

```bash
aws lambda invoke \
  --function-name process-order:production \
  response.json
```

### 🖆 Weighted Alias Routing

An alias can distribute traffic between two published versions.

For example:

* 90% traffic to version 3.
* 10% traffic to version 4.

Example:

```bash
aws lambda update-alias \
  --function-name process-order \
  --name production \
  --function-version 3 \
  --routing-config '{"AdditionalVersionWeights":{"4":0.1}}'
```

Weighted aliases are useful for gradual deployments and canary releases.

```mermaid
flowchart TD
    A[Production Alias] --> B[90% Version 3]
    A --> C[10% Version 4]
    B --> D[Stable Function]
    C --> E[New Function]
```

### 🖆 Deployment Strategies

Common Lambda deployment strategies include:

**All-at-once deployment**

All traffic is switched to the new version.

**Canary deployment**

A small percentage of traffic is routed to the new version before increasing it.

**Linear deployment**

Traffic is gradually shifted in equal increments.

AWS CodeDeploy can automate Lambda traffic-shifting deployments with supported deployment configurations and monitoring.

# 🗁 Lambda Event Sources and Integrations

### 🖆 Amazon S3 Integration

Lambda can process S3 events such as:

* Object creation.
* Object removal.
* Object restoration.
* Other supported bucket events.

Example architecture:

```mermaid
flowchart LR
    A[User Uploads File] --> B[Amazon S3]
    B --> C[Object Created Event]
    C --> D[AWS Lambda]
    D --> E[Image or Document Processing]
    E --> F[Output S3 Bucket]
```

Example event-processing handler:

```javascript
export const handler = async (event) => {
    for (const record of event.Records ?? []) {
        const bucket = record.s3.bucket.name;
        const key = decodeURIComponent(
            record.s3.object.key.replace(/\+/g, " ")
        );

        console.log(`Processing ${bucket}/${key}`);
    }

    return {
        statusCode: 200,
        body: "Processing completed"
    };
};
```

Avoid creating a recursive trigger in which a function writes processed objects back into the same triggering prefix without appropriate filtering.

### 🖆 Amazon API Gateway Integration

API Gateway can expose Lambda functions through HTTP APIs or REST APIs.

Example request flow:

```mermaid
flowchart LR
    A[HTTP Client] --> B[API Gateway]
    B --> C[AWS Lambda]
    C --> D[Application Logic]
    D --> E[Database]
    E --> C
    C --> B
    B --> A
```

This architecture is commonly used to build serverless REST APIs.

### 🖆 Amazon DynamoDB Integration

DynamoDB Streams can capture item-level changes in a table.

Lambda can process those changes asynchronously through an event source mapping.

Typical use cases:

* Synchronizing data.
* Maintaining derived records.
* Sending notifications.
* Updating search indexes.
* Auditing data changes.

### 🖆 Amazon SQS Integration

Lambda can poll an SQS queue and process messages in batches.

```mermaid
flowchart LR
    A[Producer] --> B[Amazon SQS]
    B --> C[Lambda Event Source Mapping]
    C --> D[Lambda Function]
    D --> E[Process Message]
```

SQS integration supports controlled batch processing and scaling.

Configure:

* Batch size.
* Maximum batching window.
* Visibility timeout.
* Function timeout.
* Redrive policy.
* Dead-letter queue.
* Partial batch failure reporting where appropriate.

For reliable processing, configure the SQS visibility timeout to accommodate the expected processing and retry behavior.

### 🖆 Amazon EventBridge Integration

EventBridge can invoke Lambda based on matching events or scheduled rules.

Example:

```mermaid
flowchart TD
    A[AWS Service Event] --> B[Amazon EventBridge]
    B --> C[Event Rule]
    C --> D[Lambda Function]
    D --> E[Automated Processing]
```

EventBridge is useful for:

* Scheduled jobs.
* Infrastructure automation.
* Event routing.
* Application integration.
* Cross-service workflows.

### 🖆 Amazon SNS Integration

SNS can invoke Lambda when a message is published to a topic.

Example:

```mermaid
flowchart LR
    A[Publisher] --> B[SNS Topic]
    B --> C[Lambda Function]
    B --> D[Email Subscription]
    B --> E[SQS Subscription]
```

SNS supports fan-out architectures in which one event is delivered to multiple subscribers.

# 🗁 Lambda Error Handling and Retries

### 🖆 Function Errors

A Lambda function can fail for different reasons:

* Application exception.
* Invalid input.
* Dependency failure.
* Permission error.
* Database connection failure.
* Network timeout.
* Function timeout.
* Resource exhaustion.

Handle expected errors explicitly.

Example:

```javascript
export const handler = async (event) => {
    try {
        if (!event.orderId) {
            return {
                statusCode: 400,
                body: JSON.stringify({
                    error: "orderId is required"
                })
            };
        }

        return {
            statusCode: 200,
            body: JSON.stringify({
                message: "Order processed",
                orderId: event.orderId
            })
        };
    } catch (error) {
        console.error("Processing failed:", error);

        throw error;
    }
};
```

The decision to return an error response or throw an exception depends on the invocation source and desired retry behavior.

### 🖆 Asynchronous Retry Behavior

Asynchronous Lambda invocations have configurable retry and event-age behavior.

By default, Lambda retries function errors according to its asynchronous invocation configuration.

Configure retry behavior based on:

* Business requirements.
* Idempotency.
* Event expiration.
* Downstream service availability.
* Failure destinations.

### 🖆 Dead-Letter Queues

A dead-letter queue can receive failed asynchronous events after configured retry attempts are exhausted.

Supported destinations include SQS and SNS.

A dead-letter queue helps retain failed events for investigation and possible recovery.

### 🖆 Lambda Destinations

Asynchronous invocation destinations provide a way to route invocation records after execution completes.

Supported destination types include:

* Amazon SQS.
* Amazon SNS.
* Amazon EventBridge.
* Another Lambda function.

Success and failure destinations can be configured separately.

### 🖆 Idempotency

An idempotent function produces the same effective result when the same event is processed more than once.

This is important because distributed event systems may deliver duplicate events.

Example:

```javascript
export const handler = async (event) => {
    const eventId = event.id;

    // Check whether eventId has already been processed.
    // Store processing state using a durable data store.

    console.log("Processing event:", eventId);

    return {
        statusCode: 200,
        body: "Processed"
    };
};
```

The actual deduplication mechanism must use durable storage and appropriate conditional writes or transactions.

# 🗁 Lambda Networking and VPC Configuration

### 🖆 Default Lambda Networking

A Lambda function does not need to be attached to your VPC to access publicly available services through supported AWS service endpoints.

By default, Lambda runs in AWS-managed networking infrastructure.

### 🖆 Connecting Lambda to a VPC

Configure a Lambda function to connect to a VPC when it needs access to private resources such as:

* Private RDS databases.
* Internal application servers.
* Private cache clusters.
* Internal services.
* Private IP addresses.

A VPC-connected Lambda function uses selected subnets and security groups.

```mermaid
flowchart TD
    A[AWS Lambda] --> B[VPC Network Interface]
    B --> C[Private Subnet A]
    B --> D[Private Subnet B]
    C --> E[Amazon RDS]
    D --> E
    C --> F[Internal Application]
```

### 🖆 VPC Configuration Requirements

Typical requirements include:

* A VPC.
* Suitable subnets.
* Security groups.
* Correct routing.
* Required network connectivity.
* Appropriate permissions for Lambda to manage networking resources.

Lambda creates and manages network interfaces for VPC connectivity.

### 🖆 Accessing the Internet from a VPC-Connected Function

A VPC-connected Lambda function does not automatically gain internet access merely because it is attached to a public subnet.

For outbound IPv4 internet access, a common architecture is:

1. Place Lambda in private subnets.
2. Configure a route to a NAT Gateway.
3. Place the NAT Gateway in a public subnet.
4. Associate the public subnet with an Internet Gateway.
5. Configure the relevant security group and network ACL rules.

```mermaid
flowchart LR
    A[Lambda] --> B[Private Subnet]
    B --> C[NAT Gateway]
    C --> D[Internet Gateway]
    D --> E[Internet]
```

### 🖆 Security Groups

Security groups control network traffic associated with Lambda's VPC network interfaces.

For example, a Lambda function accessing an RDS database might require:

* Outbound access from the Lambda security group to the database port.
* Inbound access on the database security group from the Lambda security group.

Use the minimum required network access.

### 🖆 VPC Connectivity Troubleshooting

Common problems include:

* Incorrect subnet selection.
* Missing NAT Gateway.
* Incorrect route tables.
* Security group restrictions.
* Network ACL restrictions.
* Database firewall restrictions.
* DNS resolution problems.
* Exhausted subnet IP capacity.

# 🗁 Lambda Monitoring and Logging

### 🖆 Amazon CloudWatch Logs

Lambda sends function logs to Amazon CloudWatch Logs when the execution role has the required permissions.

A typical log group is:

```text
/aws/lambda/FUNCTION_NAME
```

Example:

```javascript
export const handler = async (event) => {
    console.log("Event received:", JSON.stringify(event));

    console.info("Starting processing");

    try {
        return {
            statusCode: 200,
            body: "Success"
        };
    } catch (error) {
        console.error("Execution failed:", error);
        throw error;
    }
};
```

Avoid logging passwords, access tokens, sensitive personal information, or confidential application data.

### 🖆 Lambda CloudWatch Metrics

Important metrics include:

| Metric | Description |
|---|---|
| Invocations | Number of function invocations |
| Duration | Function execution duration |
| Errors | Number of failed executions |
| Throttles | Number of throttled invocations |
| ConcurrentExecutions | Number of concurrent executions |
| AsyncEventsReceived | Asynchronous events received |
| AsyncEventsDropped | Asynchronous events discarded |
| IteratorAge | Age of the last record processed for supported stream integrations |

Metric availability depends on the invocation model and integration.

### 🖆 CloudWatch Alarms

Create alarms for operational conditions such as:

* High error count.
* High duration.
* Repeated throttling.
* High concurrency.
* Excessive stream iterator age.
* Failed asynchronous events.

### 🖆 AWS X-Ray

AWS X-Ray can help analyze distributed application execution.

It provides tracing information across supported services and application components.

A traced request might involve:

```mermaid
flowchart LR
    A[API Gateway] --> B[Lambda]
    B --> C[DynamoDB]
    B --> D[External Service]
```

Tracing helps identify latency and errors across service boundaries.

### 🖆 Lambda Insights

CloudWatch Lambda Insights provides additional operational metrics for supported Lambda functions.

It can help analyze:

* CPU utilization.
* Memory usage.
* Network activity.
* Execution environment performance.
* Cold-start behavior.

### 🖆 Structured Logging

Prefer structured JSON logs for production applications.

Example:

```javascript
export const handler = async (event, context) => {
    console.log(JSON.stringify({
        level: "INFO",
        message: "Order processing started",
        requestId: context.awsRequestId,
        orderId: event.orderId,
        timestamp: new Date().toISOString()
    }));

    return {
        statusCode: 200,
        body: "Processing started"
    };
};
```

Structured logs make searching, filtering, and analyzing application activity easier.

# 🗁 Lambda Security Best Practices

### 🖆 IAM Least Privilege

* Use a dedicated execution role for each function or logical workload.
* Grant only the permissions required.
* Restrict resource ARNs.
* Avoid wildcard actions where practical.
* Review role permissions regularly.

### 🖆 Secret Management

* Use Secrets Manager or Systems Manager Parameter Store.
* Avoid hardcoded credentials.
* Rotate secrets according to organizational requirements.
* Restrict access to sensitive configuration.

### 🖆 Network Security

* Use private subnets for private resource access.
* Restrict security group rules.
* Avoid unnecessary internet connectivity.
* Use VPC endpoints where appropriate.
* Apply network segmentation.

### 🖆 Input Validation

Validate all incoming event data.

Do not assume that events from external applications are trustworthy.

Validate:

* Required fields.
* Data types.
* Input size.
* Allowed values.
* Identifiers.
* Authorization context.

### 🖆 Dependency Security

* Keep dependencies updated.
* Remove unused packages.
* Scan dependencies for known vulnerabilities.
* Use trusted package sources.
* Pin dependency versions where appropriate.
* Rebuild and redeploy when dependencies need security updates.

### 🖆 Data Protection

* Use encryption at rest and in transit.
* Apply appropriate KMS key policies.
* Avoid sensitive data in logs.
* Restrict access to deployment artifacts.
* Protect environment configuration and secrets.

# 🗁 Lambda Pricing and Cost Optimization

### 🖆 Lambda Pricing Components

AWS Lambda pricing generally includes:

* Number of requests.
* Execution duration.
* Allocated memory.
* Additional features such as provisioned concurrency.
* Other associated service charges.

Pricing depends on Region, architecture, usage, and applicable free-tier or pricing-plan conditions.

Always consult the current AWS pricing page for exact rates.

### 🖆 Request Charges

Lambda charges for requests beyond applicable free-tier allowances.

A request is generally counted when a function is invoked.

### 🖆 Duration Charges

Duration is measured based on function execution time and configured memory.

For supported configurations, billing duration is measured in millisecond increments, subject to AWS pricing rules.

### 🖆 Cost Optimization Techniques

**Right-size memory**

Benchmark memory settings and choose the best cost-performance balance.

**Reduce execution duration**

Optimize application code, database queries, and network calls.

**Avoid unnecessary invocations**

Filter events before invoking expensive processing workflows where possible.

**Reuse connections**

Initialize reusable SDK clients and database connections outside the handler when appropriate.

**Control concurrency**

Use reserved concurrency to prevent runaway workloads.

**Use batching**

Process multiple records per invocation when the integration and application semantics support it.

**Review provisioned concurrency**

Keep provisioned capacity aligned with actual latency and traffic requirements.

### 🖆 Estimating Concurrency and Duration

Suppose a function receives:

* 200 requests per second.
* Average duration of 250 milliseconds.

\[
Concurrency = 200 \times 0.25 = 50
\]

The function requires approximately 50 concurrent executions at that average request rate and duration.

Actual concurrency can vary according to traffic bursts and execution-time distribution.

# 🗁 Managing Lambda Using AWS CLI

### 🖆 Configure AWS CLI

Configure credentials and the default Region:

```bash
aws configure
```

Verify the identity:

```bash
aws sts get-caller-identity
```

### 🖆 List Lambda Functions

```bash
aws lambda list-functions
```

### 🖆 Create a Lambda Function

Create a function using an existing execution role and ZIP package:

```bash
aws lambda create-function \
  --function-name hello-world \
  --runtime nodejs22.x \
  --role arn:aws:iam::ACCOUNT_ID:role/lambda-execution-role \
  --handler index.handler \
  --zip-file fileb://function.zip
```

Use a runtime that is supported in the target Region at deployment time.

### 🖆 Invoke a Lambda Function

```bash
aws lambda invoke \
  --function-name hello-world \
  --payload '{"name":"World"}' \
  --cli-binary-format raw-in-base64-out \
  response.json
```

### 🖆 Update Function Code

```bash
aws lambda update-function-code \
  --function-name hello-world \
  --zip-file fileb://function.zip
```

### 🖆 Update Function Configuration

```bash
aws lambda update-function-configuration \
  --function-name hello-world \
  --timeout 30 \
  --memory-size 512
```

### 🖆 View Function Configuration

```bash
aws lambda get-function-configuration \
  --function-name hello-world
```

### 🖆 Publish a Function Version

```bash
aws lambda publish-version \
  --function-name hello-world
```

### 🖆 Create an Alias

```bash
aws lambda create-alias \
  --function-name hello-world \
  --name production \
  --function-version 1
```

### 🖆 Delete a Function

```bash
aws lambda delete-function \
  --function-name hello-world
```

Deleting a function is permanent for that function resource. Verify the target before executing the command.

# 🗁 Practical Lambda Project

### 🖆 Project: Build a Serverless File Processing Function

Create a Lambda function that processes uploaded files from an S3 bucket.

**Architecture**

```mermaid
flowchart TD
    A[User Uploads File] --> B[Input S3 Bucket]
    B --> C[S3 Object Created Event]
    C --> D[Lambda Function]
    D --> E[Validate File]
    E --> F{Valid File?}
    F -->|Yes| G[Process File]
    F -->|No| H[Log Validation Error]
    G --> I[Store Result in Output Bucket]
    I --> J[CloudWatch Logs]
    H --> J
```

### 🖆 Project Requirements

Create two S3 buckets:

```text
application-input-files
application-processed-files
```

Create a Lambda function:

```text
process-uploaded-file
```

The function should:

1. Receive an S3 object-created event.
2. Extract the bucket name and object key.
3. Validate the file extension.
4. Retrieve the uploaded object.
5. Process the file.
6. Store the result in the output bucket.
7. Log processing information.
8. Handle invalid input and processing failures.

### 🖆 Example Implementation

The following Node.js example demonstrates the event structure and object retrieval. It requires the AWS SDK for JavaScript v3 S3 client to be included in the deployment package or supplied through an appropriate layer.

```javascript
import {
    S3Client,
    GetObjectCommand,
    PutObjectCommand
} from "@aws-sdk/client-s3";

const s3 = new S3Client({});

const OUTPUT_BUCKET = process.env.OUTPUT_BUCKET;

export const handler = async (event) => {
    for (const record of event.Records ?? []) {
        const inputBucket = record.s3.bucket.name;

        const key = decodeURIComponent(
            record.s3.object.key.replace(/\+/g, " ")
        );

        if (!key.toLowerCase().endsWith(".txt")) {
            console.log("Unsupported file:", key);
            continue;
        }

        const response = await s3.send(
            new GetObjectCommand({
                Bucket: inputBucket,
                Key: key
            })
        );

        const content = await response.Body.transformToString();

        const processedContent = content.toUpperCase();

        const outputKey = `processed/${key}`;

        await s3.send(
            new PutObjectCommand({
                Bucket: OUTPUT_BUCKET,
                Key: outputKey,
                Body: processedContent,
                ContentType: "text/plain"
            })
        );

        console.log({
            message: "File processed",
            inputBucket,
            inputKey: key,
            outputBucket: OUTPUT_BUCKET,
            outputKey
        });
    }

    return {
        statusCode: 200,
        body: "File processing completed"
    };
};
```

### 🖆 Required IAM Permissions

The execution role needs permissions for:

* `s3:GetObject` on the input bucket.
* `s3:PutObject` on the output bucket.
* CloudWatch Logs operations.

Restrict each permission to the relevant resources.

### 🖆 Deployment and Testing

1. Create the input and output buckets.
2. Create the Lambda execution role.
3. Attach the required IAM policies.
4. Create the Lambda function.
5. Configure the `OUTPUT_BUCKET` environment variable.
6. Configure an S3 event notification for object creation.
7. Add the necessary Lambda invocation permission for S3.
8. Upload a `.txt` file to the input bucket.
9. Inspect the output bucket.
10. Review CloudWatch Logs.

### 🖆 Expected Result

When a supported file is uploaded:

* S3 generates an object-created event.
* Lambda receives the event.
* Lambda retrieves the source file.
* The function transforms the text.
* The transformed result is stored in the output bucket.
* Execution details appear in CloudWatch Logs.

# 🗁 Lambda Troubleshooting

### 🖆 Function Does Not Invoke

Possible causes:

* Event source is not configured.
* Lambda invocation permission is missing.
* Event notification is configured incorrectly.
* Event filtering excludes the object or message.
* The event source is pointing to the wrong function or alias.

Check the event source configuration and function resource policy.

### 🖆 AccessDeniedException

Possible causes:

* Execution role lacks required permissions.
* Resource ARN is incorrect.
* Bucket policy denies access.
* KMS key policy does not permit the operation.
* A service control policy or permissions boundary restricts access.

Inspect IAM policies and resource-based policies.

### 🖆 Task Timed Out

Possible causes:

* Function timeout is too short.
* Database query is slow.
* External API does not respond.
* Network connectivity is blocked.
* The function is processing too much data.

Increase the timeout only when justified. Optimize the workload and downstream operations.

### 🖆 Out of Memory

Possible causes:

* Large files.
* Memory-intensive processing.
* Memory leaks.
* Excessive concurrency within the handler.
* Large dependency initialization.

Review CloudWatch metrics and Lambda Insights. Increase memory or redesign the processing workload.

### 🖆 Throttling Errors

Possible causes:

* Reserved concurrency limit reached.
* Account concurrency quota exhausted.
* Sudden traffic increase.
* Downstream services cannot handle the request rate.

Review concurrency metrics and downstream capacity.

### 🖆 VPC Connectivity Failure

Possible causes:

* Incorrect subnet.
* Missing route.
* Security group restrictions.
* Network ACL restrictions.
* Missing NAT Gateway for required outbound IPv4 internet access.
* DNS resolution issues.

Verify routing and network permissions from the Lambda function's VPC configuration.

### 🖆 Duplicate Event Processing

Possible causes:

* Asynchronous retry.
* Event source redelivery.
* Visibility timeout misconfiguration.
* Function failure after performing a side effect.
* Duplicate producer events.

Implement idempotency using durable event identifiers and conditional writes.

# 🗁 AWS Lambda Best Practices

### 🖆 Application Design

* Keep functions focused on a clear responsibility.
* Design functions to be stateless.
* Use idempotent processing.
* Validate event payloads.
* Handle errors explicitly.
* Avoid unnecessary initialization work.
* Reuse SDK clients and database connections where appropriate.

### 🖆 Performance

* Benchmark memory allocation.
* Reduce deployment package size.
* Optimize database queries.
* Use batching where suitable.
* Consider provisioned concurrency for latency-sensitive workloads.
* Avoid unnecessary network calls.
* Monitor execution duration.

### 🖆 Security

* Apply IAM least privilege.
* Use Secrets Manager or Parameter Store for sensitive configuration.
* Validate incoming events.
* Restrict network access.
* Encrypt sensitive data.
* Keep dependencies updated.
* Avoid sensitive information in logs.

### 🖆 Reliability

* Design for duplicate event delivery.
* Configure appropriate retries.
* Use dead-letter queues or failure destinations.
* Monitor errors and throttling.
* Configure alarms.
* Test failure scenarios.
* Use versions and aliases for controlled releases.

### 🖆 Operational Excellence

* Use infrastructure as code.
* Automate deployment pipelines.
* Separate development, staging, and production environments.
* Use structured logging.
* Enable distributed tracing where useful.
* Document event schemas.
* Monitor service quotas.

# 🗁 Practical Exercises

### 🖆 Exercise: Basic Lambda Function

Create a Lambda function that returns:

```json
{
  "message": "Hello from AWS Lambda",
  "status": "success"
}
```

Requirements:

* Use Node.js or Python.
* Configure the correct handler.
* Deploy the function.
* Invoke it from the AWS Console.
* Inspect its execution logs.

### 🖆 Exercise: Lambda Environment Variables

Create a function that reads:

```text
APP_ENV
APP_NAME
APP_VERSION
```

Return those values in a JSON response.

### 🖆 Exercise: Lambda and S3

Create a function that:

* Receives an S3 event.
* Extracts the uploaded filename.
* Logs the bucket and key.
* Validates the file extension.
* Handles invalid file types.

### 🖆 Exercise: Lambda and DynamoDB

Create a function that inserts an item into DynamoDB.

Requirements:

* Accept an item through the event.
* Validate required attributes.
* Use an execution role with restricted DynamoDB permissions.
* Handle duplicate identifiers.
* Log the result.

### 🖆 Exercise: Lambda and API Gateway

Build an HTTP endpoint using API Gateway and Lambda.

Implement:

```text
GET    /users
GET    /users/{id}
POST   /users
PUT    /users/{id}
DELETE /users/{id}
```

Use DynamoDB as the persistence layer.

### 🖆 Exercise: Lambda Concurrency

Create a function with a reserved concurrency limit.

Test:

* Normal request volume.
* Concurrent requests.
* Throttling behavior.
* CloudWatch metrics.

### 🖆 Exercise: Lambda Versioning

Publish two function versions.

Create a production alias and configure weighted traffic routing.

Observe how requests are distributed between versions.

# 🗁 Knowledge Check

### 🖆 Conceptual Questions

1. What is AWS Lambda?
2. What does serverless computing mean?
3. What is a Lambda function?
4. What is a Lambda runtime?
5. What is a Lambda handler?
6. What information does the event object contain?
7. What is the Lambda context object?
8. What is the difference between synchronous and asynchronous invocation?
9. What is poll-based invocation?
10. What is a Lambda execution environment?
11. What is a cold start?
12. What is provisioned concurrency?
13. What is reserved concurrency?
14. What is a Lambda layer?
15. What is the purpose of an execution role?
16. What is the difference between an execution role and a resource-based policy?
17. What is a Lambda alias?
18. Why are idempotent functions important?
19. How does Lambda integrate with SQS?
20. Why might a VPC-connected Lambda function require a NAT Gateway?

### 🖆 Practical Questions

1. Create and deploy a Node.js Lambda function.
2. Invoke a Lambda function using the AWS CLI.
3. Configure a function timeout and memory allocation.
4. Create a Lambda execution role with S3 read permissions.
5. Configure environment variables.
6. Publish a Lambda layer.
7. Create and invoke a published function version.
8. Configure a function alias.
9. Configure an S3 event notification.
10. Inspect Lambda logs in CloudWatch.

### 🖆 Scenario-Based Questions

**Scenario: Function receives duplicate SQS messages**

How would you prevent the same business operation from being executed more than once?

**Scenario: Function execution is slow**

Which metrics and configuration settings would you inspect before increasing memory?

**Scenario: Lambda cannot access a private RDS database**

Which VPC, subnet, route, and security group configurations would you verify?

**Scenario: Production function experiences throttling**

How would you investigate account concurrency, reserved concurrency, and downstream service capacity?

**Scenario: New function version causes production errors**

How would you use Lambda versions, aliases, and weighted routing to reduce deployment risk?

# 🗁 Summary

AWS Lambda is a serverless compute service designed to execute application code in response to events.

Key concepts include:

* Functions, handlers, runtimes, and event objects.
* Synchronous, asynchronous, and poll-based invocation.
* Deployment packages and container images.
* Execution environments and cold starts.
* Memory, timeout, and ephemeral storage.
* IAM execution roles and resource-based permissions.
* Environment variables and Lambda layers.
* Reserved and provisioned concurrency.
* Function versions and aliases.
* Event source integrations.
* Error handling, retries, and idempotency.
* VPC networking and security.
* CloudWatch monitoring and X-Ray tracing.
* Cost optimization and deployment best practices.

Lambda is a core building block for serverless applications on AWS. Combined with API Gateway, S3, DynamoDB, SQS, EventBridge, and other managed services, it enables scalable, event-driven application architectures without directly managing application servers.
