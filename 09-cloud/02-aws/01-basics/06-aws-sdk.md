# AWS SDKs

AWS Software Development Kits (SDKs) provide programming-language-specific libraries and tools for integrating applications with Amazon Web Services.

Instead of manually constructing HTTP requests, handling authentication signatures, parsing API responses, and implementing retry logic, developers can use AWS SDKs to interact with AWS services through familiar programming interfaces.

AWS SDKs are widely used in backend development, web applications, mobile applications, automation tools, microservices, and distributed systems.

# 🗁 Learning Objectives

By the end of this document, you should understand:

* What AWS SDKs are.
* How SDKs communicate with AWS services.
* The difference between AWS CLI and AWS SDKs.
* Which programming languages AWS SDKs support.
* How to install and configure AWS SDKs.
* How to authenticate applications with AWS.
* How to interact with AWS services programmatically.
* How to use AWS SDKs in backend applications.
* How to manage errors, retries, and asynchronous operations.
* How to follow SDK security best practices.

# 🗁 What Is an AWS SDK?

An AWS SDK is a collection of libraries that allows applications to communicate with AWS services programmatically.

SDKs provide abstractions around AWS service APIs and handle many implementation details.

Common SDK capabilities include:

* Authentication and request signing.
* HTTP communication.
* API request construction.
* Response deserialization.
* Error handling.
* Retry mechanisms.
* Credential provider integration.
* Service-specific operations.
* Pagination and asynchronous execution support.

For example, a Node.js application can upload a file to Amazon S3 using an SDK instead of manually implementing the S3 API request.

# 🗁 How AWS SDKs Work

AWS SDKs act as an application-level interface to AWS service APIs.

```mermaid
flowchart TD
    A["Application"] --> B["AWS SDK"]
    B --> C["Credential Provider"]
    B --> D["AWS Service Client"]
    D --> E["Request Signing"]
    E --> F["HTTPS Request"]
    F --> G["AWS Service API"]
    G --> H["AWS Resource"]
    H --> I["API Response"]
    I --> B
    B --> A
```

The general execution process:

1. An application invokes an SDK method.
2. The SDK resolves the required credentials.
3. The SDK constructs the API request.
4. The request is authenticated and signed.
5. The request is transmitted to the AWS service.
6. AWS processes the operation.
7. The service returns a response.
8. The SDK converts the response into programming-language objects.
9. The application processes the result.

# 🗁 AWS SDK vs AWS CLI

Both AWS CLI and AWS SDKs interact with AWS service APIs, but they serve different purposes.

| Feature | AWS CLI | AWS SDK |
|---|---|---|
| Interface | Command-line | Programming library |
| Primary users | Developers and administrators | Application developers |
| Interaction | Terminal commands | Application code |
| Automation | Shell scripts and pipelines | Application logic and services |
| Integration | External command execution | Direct application integration |
| Response handling | Formatted command output | Language-specific objects |
| Typical usage | Infrastructure administration | Application development |

Example using AWS CLI:

```bash
aws s3 ls
```

Example using an SDK:

```javascript
import {
  S3Client,
  ListBucketsCommand
} from "@aws-sdk/client-s3";

const client = new S3Client({
  region: "ap-southeast-1"
});

const response = await client.send(
  new ListBucketsCommand({})
);

console.log(response.Buckets);
```

The CLI is convenient for operational tasks, while SDKs are designed for direct integration into software.

# 🗁 Supported Programming Languages

AWS provides SDKs for several programming languages and development environments.

| SDK | Package or Library |
|---|---|
| JavaScript / TypeScript | AWS SDK for JavaScript v3 |
| Python | Boto3 |
| Java | AWS SDK for Java 2.x |
| .NET | AWS SDK for .NET |
| PHP | AWS SDK for PHP |
| Go | AWS SDK for Go v2 |
| Ruby | AWS SDK for Ruby |
| C++ | AWS SDK for C++ |
| Rust | AWS SDK for Rust |

AWS also provides specialized SDKs and tools for mobile and other development environments.

Official documentation:

<https://aws.amazon.com/developer/tools/>

# 🗁 AWS SDK for JavaScript v3

The AWS SDK for JavaScript v3 is designed for JavaScript and TypeScript applications.

It supports:

* Node.js applications.
* Browser-based applications.
* Server-side applications.
* AWS Lambda functions.
* Microservices.
* Backend APIs.

Version 3 uses a modular package architecture.

Instead of installing one large package containing every service client, developers install only the packages required by their applications.

For example:

```bash
npm install @aws-sdk/client-s3
```

For EC2:

```bash
npm install @aws-sdk/client-ec2
```

For DynamoDB:

```bash
npm install @aws-sdk/client-dynamodb
```

For SQS:

```bash
npm install @aws-sdk/client-sqs
```

# 🗁 AWS SDK for JavaScript v3 Architecture

The modular design separates service clients and commands.

```mermaid
flowchart TD
    A["Node.js Application"] --> B["AWS SDK v3"]
    B --> C["S3 Client"]
    B --> D["EC2 Client"]
    B --> E["DynamoDB Client"]
    C --> F["S3 Commands"]
    D --> G["EC2 Commands"]
    E --> H["DynamoDB Commands"]
    F --> I["AWS Service APIs"]
    G --> I
    H --> I
```

Each service client provides operations through command objects.

The application creates a client and sends the appropriate command.

# 🗁 Installing AWS SDK for JavaScript

Create a Node.js project:

```bash
mkdir aws-sdk-project
cd aws-sdk-project
npm init -y
```

Install the S3 client:

```bash
npm install @aws-sdk/client-s3
```

For TypeScript projects:

```bash
npm install -D typescript tsx @types/node
```

Create an application file:

```text
aws-sdk-project/
├── node_modules/
├── package.json
└── index.js
```

# 🗁 Configuring an AWS SDK Client

An SDK client represents a connection interface to a particular AWS service.

Example:

```javascript
import { S3Client } from "@aws-sdk/client-s3";

const s3 = new S3Client({
  region: "ap-southeast-1"
});

export default s3;
```

The client uses the AWS SDK credential provider chain by default.

It can retrieve credentials from supported sources such as:

* Environment variables.
* Shared AWS credentials and configuration files.
* IAM Identity Center configuration.
* IAM roles attached to AWS compute environments.
* Web identity credentials.
* Other supported credential providers.

Avoid hardcoding credentials in application source code.

# 🗁 Understanding AWS SDK Clients and Commands

AWS SDK for JavaScript v3 uses service clients and command objects.

**Client**

A client represents an AWS service and contains its configuration.

**Command**

A command represents an operation to execute against that service.

For example:

| Client | Command | Purpose |
|---|---|---|
| `S3Client` | `ListBucketsCommand` | List buckets |
| `S3Client` | `PutObjectCommand` | Upload an object |
| `S3Client` | `GetObjectCommand` | Retrieve an object |
| `S3Client` | `DeleteObjectCommand` | Delete an object |
| `EC2Client` | `DescribeInstancesCommand` | List instance information |
| `DynamoDBClient` | `GetItemCommand` | Retrieve an item |

# 🗁 Listing S3 Buckets Using JavaScript

Create `index.js`:

```javascript
import {
  S3Client,
  ListBucketsCommand
} from "@aws-sdk/client-s3";

const s3 = new S3Client({
  region: "ap-southeast-1"
});

async function listBuckets() {
  try {
    const response = await s3.send(
      new ListBucketsCommand({})
    );

    for (const bucket of response.Buckets ?? []) {
      console.log(bucket.Name);
    }
  } catch (error) {
    console.error("Unable to list buckets:", error);
  }
}

listBuckets();
```

Run:

```bash
node index.js
```

The authenticated identity needs permission to list the account's S3 buckets.

# 🗁 Uploading Files to Amazon S3

The `PutObjectCommand` uploads an object to an S3 bucket.

```javascript
import {
  S3Client,
  PutObjectCommand
} from "@aws-sdk/client-s3";

import { readFile } from "node:fs/promises";

const s3 = new S3Client({
  region: "ap-southeast-1"
});

async function uploadFile() {
  const file = await readFile("./notes.txt");

  const command = new PutObjectCommand({
    Bucket: "hands-on-notes-example-bucket",
    Key: "documents/notes.txt",
    Body: file,
    ContentType: "text/plain"
  });

  const response = await s3.send(command);

  console.log("Upload completed:", response);
}

uploadFile().catch(console.error);
```

Important parameters:

| Parameter | Description |
|---|---|
| `Bucket` | Target S3 bucket |
| `Key` | Object key or destination path |
| `Body` | Object content |
| `ContentType` | MIME type of the object |

The identity requires appropriate S3 upload permissions.

# 🗁 Downloading Objects from Amazon S3

Use `GetObjectCommand` to retrieve an object.

```javascript
import {
  S3Client,
  GetObjectCommand
} from "@aws-sdk/client-s3";

import { writeFile } from "node:fs/promises";

const s3 = new S3Client({
  region: "ap-southeast-1"
});

async function downloadFile() {
  const response = await s3.send(
    new GetObjectCommand({
      Bucket: "hands-on-notes-example-bucket",
      Key: "documents/notes.txt"
    })
  );

  await writeFile(
    "./downloaded-notes.txt",
    await response.Body.transformToByteArray()
  );

  console.log("Download completed.");
}

downloadFile().catch(console.error);
```

The identity requires permission to retrieve the requested object.

# 🗁 AWS SDK for Python (Boto3)

Boto3 is the AWS SDK for Python.

It allows Python applications to interact with AWS services using Python objects and methods.

Common use cases include:

* Cloud automation.
* Infrastructure management.
* Data processing.
* Serverless applications.
* Administrative scripts.
* Backend services.

Official documentation:

<https://boto3.amazonaws.com/v1/documentation/api/latest/index.html>

# 🗁 Installing Boto3

Install Boto3 using pip:

```bash
pip install boto3
```

For an isolated development environment:

```bash
python -m venv .venv
```

Activate on Linux or macOS:

```bash
source .venv/bin/activate
```

Activate on Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Install Boto3:

```bash
pip install boto3
```

# 🗁 Creating a Boto3 Session

A Boto3 session manages configuration and credentials for AWS service access.

```python
import boto3

session = boto3.Session(
    region_name="ap-southeast-1"
)

print(session.region_name)
```

The session uses the configured AWS credential provider chain unless credentials are explicitly supplied.

# 🗁 Boto3 Client vs Resource

Boto3 provides two major service interaction abstractions.

**Client**

A low-level interface that maps closely to AWS service API operations.

**Resource**

A higher-level object-oriented interface available for supported services.

Example using a client:

```python
import boto3

s3 = boto3.client(
    "s3",
    region_name="ap-southeast-1"
)

response = s3.list_buckets()

for bucket in response["Buckets"]:
    print(bucket["Name"])
```

Example using a resource:

```python
import boto3

s3 = boto3.resource(
    "s3",
    region_name="ap-southeast-1"
)

for bucket in s3.buckets.all():
    print(bucket.name)
```

The resource interface is available only for services that provide resource abstractions.

# 🗁 Listing S3 Buckets Using Boto3

```python
import boto3

s3 = boto3.client("s3")

response = s3.list_buckets()

for bucket in response.get("Buckets", []):
    print(bucket["Name"])
```

Boto3 automatically uses the configured credential provider chain.

# 🗁 Uploading Files Using Boto3

```python
import boto3

s3 = boto3.client(
    "s3",
    region_name="ap-southeast-1"
)

s3.upload_file(
    "notes.txt",
    "hands-on-notes-example-bucket",
    "documents/notes.txt"
)

print("Upload completed.")
```

The `upload_file` method is a managed transfer operation that can handle multipart uploads when appropriate.

# 🗁 Downloading Files Using Boto3

```python
import boto3

s3 = boto3.client(
    "s3",
    region_name="ap-southeast-1"
)

s3.download_file(
    "hands-on-notes-example-bucket",
    "documents/notes.txt",
    "downloaded-notes.txt"
)

print("Download completed.")
```

# 🗁 AWS SDK for Java

AWS SDK for Java 2.x provides libraries for integrating Java applications with AWS.

Install the required dependency using Maven.

Example S3 dependency:

```xml
<dependency>
    <groupId>software.amazon.awssdk</groupId>
    <artifactId>s3</artifactId>
    <version>${aws.sdk.version}</version>
</dependency>
```

The `aws.sdk.version` property should reference a current compatible SDK release.

Example Java application:

```java
import software.amazon.awssdk.regions.Region;
import software.amazon.awssdk.services.s3.S3Client;
import software.amazon.awssdk.services.s3.model.ListBucketsResponse;

public class Main {

    public static void main(String[] args) {

        try (S3Client s3 = S3Client.builder()
                .region(Region.AP_SOUTHEAST_1)
                .build()) {

            ListBucketsResponse response =
                s3.listBuckets();

            response.buckets().forEach(bucket ->
                System.out.println(bucket.name())
            );
        }
    }
}
```

The SDK uses its configured credential provider chain to authenticate requests.

# 🗁 AWS SDK Credential Provider Chain

SDKs need credentials to authenticate requests to AWS.

A credential provider chain checks supported credential sources according to the SDK's resolution rules.

Typical sources include:

* Environment variables.
* Shared credentials files.
* Shared AWS configuration files.
* IAM Identity Center.
* Web identity credentials.
* Container credentials.
* Instance profile credentials.

For example, an application running on EC2 can obtain temporary credentials through an attached IAM role.

This avoids embedding access keys in the application.

# 🗁 IAM Roles for Applications

IAM roles allow applications to obtain temporary AWS credentials.

For example, an EC2 application can use an instance profile associated with an IAM role.

```mermaid
flowchart TD
    A["EC2 Instance"] --> B["Attached IAM Role"]
    B --> C["Instance Metadata Service"]
    C --> D["Temporary Credentials"]
    D --> E["AWS SDK"]
    E --> F["AWS Service API"]
    F --> G["Authorized Resource"]
```

The application can use its SDK without manually storing long-lived access keys.

The IAM role should have only the permissions required by the application.

# 🗁 AWS SDK Configuration Options

SDK clients can accept configuration options such as:

| Configuration | Purpose |
|---|---|
| Region | Selects the AWS Region |
| Credentials | Provides authentication information |
| Endpoint | Configures a service endpoint |
| Retry strategy | Controls retry behavior |
| HTTP client | Configures HTTP communication |
| Timeout | Controls request timing behavior |
| Logger | Supports diagnostic logging |

Example JavaScript client:

```javascript
import { S3Client } from "@aws-sdk/client-s3";

const s3 = new S3Client({
  region: "ap-southeast-1",
  maxAttempts: 3
});
```

The `maxAttempts` option controls the maximum number of attempts, including the initial request.

# 🗁 Error Handling in AWS SDKs

AWS SDK operations can fail for different reasons.

Common error categories include:

* Authentication failures.
* Authorization failures.
* Missing resources.
* Invalid request parameters.
* Service throttling.
* Network failures.
* Service-side errors.

JavaScript example:

```javascript
import {
  S3Client,
  ListBucketsCommand
} from "@aws-sdk/client-s3";

const s3 = new S3Client({
  region: "ap-southeast-1"
});

async function main() {
  try {
    const response = await s3.send(
      new ListBucketsCommand({})
    );

    console.log(response.Buckets);
  } catch (error) {
    console.error("AWS operation failed.");
    console.error("Error name:", error.name);
    console.error("Error message:", error.message);
  }
}

main();
```

Applications should distinguish between retryable errors and permanent failures.

For example, a temporary throttling response may justify a retry, while an authorization failure generally requires a permissions correction.

# 🗁 Retry Behavior

AWS SDKs provide retry mechanisms for certain transient failures.

Examples include:

* Throttling.
* Temporary service errors.
* Some network failures.
* Retryable server responses.

A retry strategy helps applications handle temporary service disruptions.

However, not every operation is safe to retry blindly.

For example, a request that creates a resource may have side effects if repeated without appropriate idempotency controls.

Design retry behavior according to the operation's semantics.

# 🗁 Pagination in AWS SDKs

Some AWS APIs return results in multiple pages.

SDKs provide pagination support to retrieve large collections of resources.

JavaScript example:

```javascript
import {
  S3Client,
  paginateListObjectsV2
} from "@aws-sdk/client-s3";

const s3 = new S3Client({
  region: "ap-southeast-1"
});

async function listObjects() {
  const paginator = paginateListObjectsV2(
    { client: s3 },
    {
      Bucket: "hands-on-notes-example-bucket"
    }
  );

  for await (const page of paginator) {
    for (const object of page.Contents ?? []) {
      console.log(object.Key);
    }
  }
}

listObjects().catch(console.error);
```

Pagination avoids relying on a single response for potentially large collections.

# 🗁 Asynchronous Operations

Many AWS SDK operations involve network communication and should not block the application's main execution flow unnecessarily.

JavaScript SDK v3 supports asynchronous operations using Promises.

Example:

```javascript
const response = await s3.send(
  new ListBucketsCommand({})
);
```

The `await` keyword waits for the operation to resolve within the asynchronous function.

Multiple independent requests can also be executed concurrently:

```javascript
const [buckets, identity] = await Promise.all([
  listBuckets(),
  getIdentity()
]);
```

This can reduce total execution time when operations are independent.

The application should still handle individual failures and resource limits appropriately.

# 🗁 AWS SDK in Backend Applications

AWS SDKs are frequently used in backend services.

Common integrations include:

| AWS Service | Backend Use Case |
|---|---|
| S3 | File and object storage |
| SES | Transactional email |
| SQS | Message processing |
| SNS | Notifications |
| DynamoDB | Application data storage |
| RDS | Relational database access |
| Secrets Manager | Secret retrieval |
| Parameter Store | Configuration management |
| CloudWatch | Metrics and logs |

A typical backend architecture might look like this:

```mermaid
flowchart TD
    U["Client Application"] --> API["Backend API"]
    API --> SDK["AWS SDK"]

    SDK --> S3["Amazon S3"]
    SDK --> DB["Amazon DynamoDB"]
    SDK --> Q["Amazon SQS"]
    SDK --> SM["Secrets Manager"]
```

The backend application uses SDK clients to communicate with AWS services according to its assigned permissions.

# 🗁 Example: Integrating AWS SDK with Express

Install dependencies:

```bash
npm install express @aws-sdk/client-s3
```

Create `server.js`:

```javascript
import express from "express";

import {
  S3Client,
  ListBucketsCommand
} from "@aws-sdk/client-s3";

const app = express();

const s3 = new S3Client({
  region: process.env.AWS_REGION
});

app.get("/buckets", async (req, res) => {
  try {
    const response = await s3.send(
      new ListBucketsCommand({})
    );

    const buckets = (response.Buckets ?? []).map(
      bucket => bucket.Name
    );

    res.json({ buckets });
  } catch (error) {
    console.error("S3 request failed:", error);

    res.status(500).json({
      message: "Unable to retrieve buckets"
    });
  }
});

app.listen(3000, () => {
  console.log("Server running on port 3000");
});
```

Configure the environment:

```bash
export AWS_REGION=ap-southeast-1
```

Run the application:

```bash
node server.js
```

The application requires an authenticated AWS identity with permission to list buckets.

In a production application, avoid exposing infrastructure administration operations through public endpoints without appropriate authentication and authorization.

# 🗁 AWS SDK and Infrastructure as Code

AWS SDKs and Infrastructure as Code (IaC) tools solve related but different problems.

**AWS SDK**

Provides programmatic access to AWS service operations from application code.

**Infrastructure as Code**

Defines infrastructure declaratively or through specialized configuration frameworks.

Examples of IaC tools include:

* AWS CloudFormation.
* AWS CDK.
* Terraform.

AWS CDK itself uses programming languages to define infrastructure and synthesizes those definitions into CloudFormation templates.

An SDK should not automatically be treated as a replacement for declarative infrastructure management.

# 🗁 AWS SDK Security Best Practices

* Prefer IAM roles and temporary credentials.
* Avoid hardcoding access keys and secret keys.
* Use least-privilege IAM policies.
* Keep SDK dependencies updated.
* Use secure HTTPS endpoints.
* Avoid logging sensitive request data.
* Handle authentication failures appropriately.
* Validate application input before making AWS requests.
* Use idempotency controls for operations that may be retried.
* Configure appropriate timeouts and retry behavior.
* Keep secrets in dedicated secret-management systems.
* Use separate identities for different application environments.

# 🗁 Common AWS SDK Problems

**Unable to locate credentials**

Possible causes:

* No credentials are configured.
* The expected profile is unavailable.
* Environment variables are missing.
* An attached role is not configured correctly.

**Access denied**

Possible causes:

* Missing IAM permissions.
* Explicit deny in an IAM policy.
* Resource policy restrictions.
* Service control policy restrictions.

**Incorrect Region**

Possible causes:

* Client configured with the wrong Region.
* Resource exists in another Region.
* Service endpoint does not match the resource location.

**Module not found**

Possible causes:

* Required SDK package is not installed.
* Incorrect package name.
* Incorrect import statement.
* Dependency installation failure.

**Request throttling**

Possible causes:

* Too many requests.
* Service quotas.
* Concurrent workloads exceeding service limits.

**Network errors**

Possible causes:

* DNS resolution problems.
* Firewall restrictions.
* Proxy configuration.
* Network connectivity failures.

# 🗁 Practical Exercises

**Exercise: Install AWS SDK for JavaScript**

1. Create a Node.js project.
2. Initialize the package configuration.
3. Install the S3 client.
4. Create an S3 client instance.
5. Configure the Region.
6. Verify authentication.

Commands:

```bash
mkdir aws-sdk-practice
cd aws-sdk-practice

npm init -y

npm install @aws-sdk/client-s3
```

**Exercise: List S3 Buckets**

Create a JavaScript program that:

1. Creates an S3 client.
2. Executes `ListBucketsCommand`.
3. Iterates over the returned buckets.
4. Prints their names.
5. Handles errors.

**Exercise: Upload and Download Files**

Create a program that:

1. Reads a local text file.
2. Uploads it to S3.
3. Retrieves the uploaded object.
4. Saves the downloaded content locally.
5. Verifies that the contents match.

**Exercise: Explore Boto3**

1. Create a Python virtual environment.
2. Install Boto3.
3. Create an S3 client.
4. List available buckets.
5. Upload a test file.
6. Download the object.

**Exercise: Backend Integration**

Build an Express API with endpoints that:

* List accessible S3 buckets.
* Upload a file to an authorized bucket.
* Retrieve an object.
* Delete an object.

Apply authentication and authorization before exposing resource operations.

**Exercise: Compare SDK and CLI**

Perform the same S3 listing operation using both:

```bash
aws s3 ls
```

Then implement the equivalent operation using the JavaScript SDK.

Compare:

* Authentication.
* Configuration.
* Error handling.
* Output processing.
* Integration with application logic.

# 🗁 Key Takeaways

* AWS SDKs allow applications to interact with AWS services programmatically.
* SDKs abstract API requests, authentication signing, response parsing, and other implementation details.
* AWS provides SDKs for several programming languages.
* AWS SDK for JavaScript v3 uses modular service packages and command objects.
* Boto3 is the official AWS SDK for Python.
* SDK clients use credential provider chains to authenticate requests.
* IAM roles and temporary credentials are preferred for production workloads.
* Retry handling, pagination, and asynchronous operations are important SDK capabilities.
* SDKs are useful for backend services, automation, and cloud-native application development.
* Secure credential management and least-privilege permissions remain essential.

# 🗁 Further Learning

* [AWS Developer Tools](https://aws.amazon.com/developer/tools/)
* [AWS SDKs and Tools Reference](https://docs.aws.amazon.com/sdkref/latest/guide/overview.html)
* [AWS SDK for JavaScript v3](https://docs.aws.amazon.com/AWSJavaScriptSDK/v3/latest/)
* [AWS SDK for JavaScript v3 GitHub](https://github.com/aws/aws-sdk-js-v3)
* [Boto3 Documentation](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html)
* [AWS SDK for Java 2.x](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/home.html)
* [AWS SDK for .NET](https://docs.aws.amazon.com/sdk-for-net/)
* [AWS IAM Roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html)
