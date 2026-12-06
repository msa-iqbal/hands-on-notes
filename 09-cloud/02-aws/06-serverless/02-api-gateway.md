# Amazon API Gateway

Amazon API Gateway is a fully managed AWS service for creating, publishing, securing, monitoring, and managing APIs.

It acts as an entry point between clients and backend services. Applications can use API Gateway to expose HTTP endpoints that invoke AWS Lambda functions, communicate with other AWS services, or forward requests to HTTP-based backend applications.

API Gateway supports three primary API types:

* **HTTP APIs:** Lightweight APIs designed for low-latency, cost-effective HTTP workloads.
* **REST APIs:** Feature-rich APIs with advanced request and response transformation, API keys, usage plans, caching, and other API management capabilities.
* **WebSocket APIs:** APIs that support persistent, bidirectional communication between clients and backend services.

API Gateway is commonly used with Lambda to build serverless applications, but it is not limited to serverless architectures. It can also integrate with HTTP services, AWS services, and other supported backend systems.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* What Amazon API Gateway is and why it is used.
* API Gateway architecture and request lifecycle.
* Differences between HTTP APIs, REST APIs, and WebSocket APIs.
* API resources, methods, routes, integrations, and stages.
* Lambda and HTTP backend integrations.
* Request and response transformations.
* Authentication and authorization.
* CORS configuration.
* API keys, usage plans, throttling, and quotas.
* Custom domain names and API deployment.
* Logging, monitoring, and troubleshooting.
* Managing APIs through the AWS Console and CLI.
* Building a serverless API using API Gateway and Lambda.

# 🗁 API Gateway Fundamentals

### 🖆 What Is an API Gateway?

An API Gateway is an API entry point that receives client requests and forwards them to appropriate backend services.

Without an API Gateway, clients may need to communicate directly with multiple backend services.

With an API Gateway, clients communicate through a centralized endpoint.

```mermaid
flowchart TD
    A[Client Applications] --> B[Amazon API Gateway]
    B --> C[Authentication and Authorization]
    C --> D[Request Routing]
    D --> E[AWS Lambda]
    D --> F[HTTP Backend]
    D --> G[AWS Service]
    E --> H[Response]
    F --> H
    G --> H
    H --> B
    B --> A
```

API Gateway can provide:

* API endpoint management.
* Request routing.
* Authentication and authorization integration.
* Request validation.
* Request and response transformation.
* Throttling and quota management.
* CORS support.
* Logging and monitoring.
* API versioning and stage management.
* Custom domain names.

### 🖆 Why Use API Gateway?

Consider an application with several backend services:

```text
/users
/orders
/products
/payments
/notifications
```

Without a centralized API entry point, clients may need to know the individual backend addresses and communication details.

API Gateway provides a consistent interface for accessing these services.

Benefits include:

**Centralized API management**

Manage API routes, integrations, authorization, and deployment through a common service.

**Backend abstraction**

Clients do not need to know the internal addresses or implementation details of backend services.

**Security integration**

Integrate with IAM, Lambda authorizers, Amazon Cognito for supported API types, and other authorization mechanisms.

**Traffic management**

Apply throttling and quota controls to help manage incoming traffic.

**Observability**

Monitor API requests, latency, errors, and integration behavior.

**Serverless integration**

Connect HTTP requests directly to Lambda functions without maintaining an API server.

### 🖆 API Gateway vs Traditional Web Server

| Feature | Traditional Web Server | API Gateway |
|---|---|---|
| Infrastructure | Usually managed by application team | Fully managed AWS service |
| Request handling | Application server handles requests | Routes requests to integrations |
| Scaling | Configure infrastructure scaling | Managed service scaling |
| Authentication | Implement or integrate | Built-in authorization options |
| Request transformation | Application middleware | Supported gateway features |
| API management | Application-specific | Centralized API configuration |
| Backend integration | Application code | Configured integrations |

API Gateway does not replace all application-server responsibilities. Business logic, data processing, and domain rules generally remain in backend services.

# 🗁 API Gateway Architecture

### 🖆 High-Level Architecture

A typical serverless API architecture combines API Gateway, Lambda, and a database.

```mermaid
flowchart TD
    A[Web or Mobile Client] --> B[Amazon API Gateway]
    B --> C[Authentication]
    C --> D[Route Selection]
    D --> E[AWS Lambda]
    E --> F[Amazon DynamoDB]
    E --> G[Amazon S3]
    E --> H[External Service]
    E --> I[Amazon CloudWatch]
    E --> B
    B --> A
```

### 🖆 API Request Lifecycle

A typical request follows these steps:

1. A client sends an HTTP request to an API endpoint.
2. API Gateway receives the request.
3. The gateway applies configured authorization and validation.
4. API Gateway selects the matching route or resource and method.
5. The configured integration receives the request.
6. The backend processes the request.
7. The backend returns a response.
8. API Gateway applies any configured response processing.
9. The client receives the HTTP response.

The exact processing stages depend on the API type and integration configuration.

### 🖆 API Gateway Components

| Component | Description |
|---|---|
| API | The API definition and configuration |
| Resource | A path element in a REST API |
| Method | An HTTP operation associated with a REST API resource |
| Route | A route key used by HTTP and WebSocket APIs |
| Integration | The backend connection |
| Stage | A deployment environment or API deployment reference |
| Deployment | A deployable snapshot of API configuration |
| Authorizer | A mechanism for controlling API access |
| Custom domain | A user-defined API hostname |
| API mapping | Connects a custom domain and path to an API stage |

# 🗁 API Gateway API Types

### 🖆 HTTP API

HTTP APIs provide a lightweight way to expose HTTP endpoints.

They are suitable for many common application APIs.

Typical characteristics include:

* Lower operational complexity.
* Support for Lambda integrations.
* Support for HTTP backend integrations.
* JWT authorization support.
* IAM authorization support.
* CORS configuration.
* Automatic deployments when enabled for a stage.
* Custom domain support.

Example routes:

```text
GET    /users
GET    /users/{id}
POST   /users
PUT    /users/{id}
DELETE /users/{id}
```

HTTP APIs are often a good starting point for new serverless HTTP workloads.

### 🖆 REST API

REST APIs provide additional API management features and more advanced request processing capabilities.

Features include:

* Resource and method configuration.
* Request and response transformation.
* Request validation.
* API keys and usage plans.
* API caching.
* Gateway responses.
* Resource policies.
* Private API endpoints.
* Advanced integration configuration.
* Execution logging.

REST APIs are useful when the application requires capabilities that are not available in HTTP APIs.

### 🖆 WebSocket API

WebSocket APIs support persistent, bidirectional communication between clients and backend services.

Unlike ordinary HTTP request-response communication, a WebSocket connection remains open until it is closed.

Typical use cases include:

* Chat applications.
* Real-time notifications.
* Collaborative applications.
* Live dashboards.
* Multiplayer applications.
* Real-time monitoring interfaces.

WebSocket APIs use route keys such as:

* `$connect`
* `$disconnect`
* `$default`

Custom routes can also be configured.

Example architecture:

```mermaid
flowchart TD
    A[WebSocket Client] <-->|Persistent Connection| B[API Gateway WebSocket API]
    B --> C[$connect Route]
    B --> D[Message Route]
    B --> E[$disconnect Route]
    D --> F[Lambda Function]
    F --> G[DynamoDB]
    F --> H[Other Services]
    F --> B
```

### 🖆 HTTP API vs REST API vs WebSocket API

| Feature | HTTP API | REST API | WebSocket API |
|---|---|---|---|
| Primary purpose | HTTP APIs | Feature-rich REST-style APIs | Bidirectional communication |
| Communication | Request-response | Request-response | Persistent connection |
| Lambda integration | Yes | Yes | Yes |
| HTTP backend integration | Yes | Yes | Not its primary integration model |
| JWT authorization | Yes | Through supported authorizer mechanisms | Through supported connection and route authorization mechanisms |
| IAM authorization | Yes | Yes | Yes |
| API keys and usage plans | No | Yes | No equivalent REST API usage-plan model |
| API caching | No | Yes | Not a standard WebSocket API feature |
| Request transformation | More limited | Advanced mapping capabilities | Route and integration-specific handling |
| Common use case | Serverless application API | Advanced API management | Chat and real-time applications |

Choose an API type based on required features rather than assuming that every application needs a REST API.

# 🗁 REST API Resources and Methods

### 🖆 What Is an API Resource?

A resource represents a path in a REST API.

For example:

```text
/users
/orders
/products
/payments
```

Resources can contain nested paths:

```text
/users
/users/{userId}
/users/{userId}/orders
/users/{userId}/orders/{orderId}
```

The `{userId}` and `{orderId}` segments are path parameters.

### 🖆 What Is an API Method?

An HTTP method defines the operation associated with a REST API resource.

Common methods include:

| Method | Typical Purpose |
|---|---|
| GET | Retrieve data |
| POST | Create or submit data |
| PUT | Replace a resource |
| PATCH | Partially update a resource |
| DELETE | Remove a resource |
| OPTIONS | Handle preflight requests or provide supported methods |
| HEAD | Retrieve response headers without a response body |

Example API design:

```text
/users
    GET
    POST

/users/{userId}
    GET
    PUT
    PATCH
    DELETE
```

### 🖆 REST API Resource Hierarchy

```mermaid
flowchart TD
    A[API Root] --> B[/users]
    B --> C[GET]
    B --> D[POST]
    B --> E[/{userId}]
    E --> F[GET]
    E --> G[PUT]
    E --> H[PATCH]
    E --> I[DELETE]
```

### 🖆 Path Parameters

Path parameters identify a specific resource.

Example:

```text
GET /users/1001
```

The route contains:

```text
/users/{userId}
```

The parameter value is:

```text
userId = 1001
```

A Lambda integration can receive this information through the event payload.

### 🖆 Query Parameters

Query parameters provide optional request information.

Example:

```text
GET /users?page=2&limit=20
```

Parameters:

```text
page = 2
limit = 20
```

Common uses include:

* Pagination.
* Filtering.
* Sorting.
* Search terms.
* Optional response fields.

### 🖆 Request Headers

HTTP headers carry metadata about a request.

Examples:

```http
Content-Type: application/json
Accept: application/json
Authorization: Bearer TOKEN
X-Request-Id: request-123
```

Headers can communicate content types, authentication information, and application metadata.

# 🗁 API Gateway Integrations

### 🖆 What Is an Integration?

An integration connects an API route or method to a backend service.

The integration determines how API Gateway forwards the request and receives the backend response.

Common integration targets include:

* AWS Lambda.
* HTTP endpoints.
* AWS service actions.
* Other supported AWS integration types.

### 🖆 Lambda Proxy Integration

Lambda proxy integration forwards request information to a Lambda function and returns the function's response through API Gateway.

The function receives an event containing request information.

Example simplified event:

```json
{
  "version": "2.0",
  "routeKey": "GET /users/{userId}",
  "rawPath": "/users/1001",
  "pathParameters": {
    "userId": "1001"
  },
  "queryStringParameters": {
    "include": "profile"
  },
  "headers": {
    "accept": "application/json"
  },
  "requestContext": {
    "http": {
      "method": "GET",
      "path": "/users/1001"
    }
  }
}
```

The exact event structure depends on the API type and payload format version.

Example Node.js handler:

```javascript
export const handler = async (event) => {
    const userId = event.pathParameters?.userId;

    return {
        statusCode: 200,
        headers: {
            "content-type": "application/json"
        },
        body: JSON.stringify({
            message: "User retrieved successfully",
            userId
        })
    };
};
```

### 🖆 Lambda Non-Proxy Integration

In a non-proxy Lambda integration, API Gateway can use mapping templates to transform incoming requests into a custom payload.

It can also transform Lambda responses into an HTTP response.

This provides more control over request and response mapping but requires additional configuration.

### 🖆 HTTP Integration

API Gateway can forward requests to an HTTP backend.

Example:

```text
Client
  |
  v
API Gateway
  |
  v
https://internal-api.example.com
```

This can be useful when the backend is hosted on:

* Amazon EC2.
* Amazon ECS.
* Amazon EKS.
* An application load balancer.
* An external HTTP service.

The backend must be reachable through the configured integration architecture.

### 🖆 AWS Service Integration

API Gateway can integrate with supported AWS services.

For example, an API may be configured to interact with an AWS service without requiring a Lambda function for every request.

This can reduce an additional compute hop for suitable operations.

The integration requires correct request mapping and IAM permissions.

### 🖆 Integration Comparison

| Integration | Description | Typical Use |
|---|---|---|
| Lambda proxy | Forwards request information to Lambda | Serverless application logic |
| Lambda custom | Uses mapping templates and custom transformations | Advanced request and response mapping |
| HTTP proxy | Forwards requests to an HTTP backend | Existing web services |
| AWS service | Invokes supported AWS service operations | Direct service integration |

# 🗁 API Gateway Stages and Deployments

### 🖆 What Is a Stage?

A stage represents a named deployment environment or deployment reference for an API.

Common stage names include:

```text
development
staging
production
```

A REST API stage points to a deployment snapshot.

An HTTP API stage can be configured for automatic deployment or manual deployment.

### 🖆 Stage Architecture

```mermaid
flowchart TD
    A[API Configuration] --> B[Deployment]
    B --> C[Development Stage]
    B --> D[Staging Stage]
    B --> E[Production Stage]
    C --> F[Development Backend]
    D --> G[Staging Backend]
    E --> H[Production Backend]
```

Separate environments may use different backend configurations and authorization settings.

### 🖆 REST API Deployment

For a REST API, configuration changes generally need to be deployed before they become available through a stage.

A deployment creates a snapshot of the API configuration.

Example CLI command:

```bash
aws apigateway create-deployment \
  --rest-api-id API_ID \
  --stage-name production
```

### 🖆 HTTP API Auto Deployment

HTTP APIs can use automatic deployment.

When automatic deployment is enabled for a stage, changes to the API configuration can be deployed automatically.

For controlled releases, configure the stage according to the desired deployment workflow.

### 🖆 Stage Variables

REST API stage variables provide configuration values associated with a stage.

They can be used in supported integration configuration contexts.

Example:

```text
development:
    backend = dev-service

production:
    backend = prod-service
```

Stage variables are configuration values, not a secure secret-management system. Use an appropriate secrets service for credentials.

# 🗁 Authentication and Authorization

### 🖆 Authentication vs Authorization

Authentication determines who is making a request.

Authorization determines what that identity is allowed to do.

For example:

* Authentication: Is this request from a valid user?
* Authorization: Can this user access the requested order?

API Gateway supports multiple authorization mechanisms depending on API type.

### 🖆 IAM Authorization

IAM authorization uses AWS Signature Version 4 to authenticate and authorize requests.

The caller signs the request using AWS credentials.

It is useful for:

* Internal AWS applications.
* Service-to-service communication.
* Applications with IAM identities.
* Private AWS workloads.

IAM policies and API resource policies determine access.

### 🖆 Lambda Authorizers

A Lambda authorizer is a Lambda function that evaluates an incoming request and returns an authorization decision.

It can use information such as:

* Authorization headers.
* Bearer tokens.
* Request parameters.
* Identity information.

Lambda authorizers are supported by REST APIs and HTTP APIs, with different configuration options.

Example architecture:

```mermaid
flowchart TD
    A[Client Request] --> B[API Gateway]
    B --> C[Lambda Authorizer]
    C --> D{Authorized?}
    D -->|Yes| E[Backend Integration]
    D -->|No| F[Unauthorized Response]
    E --> G[Response]
```

### 🖆 Cognito User Pools Authorization

REST APIs can use Amazon Cognito user pool authorizers.

HTTP APIs support JWT authorizers, which can be configured with an appropriate identity provider such as Amazon Cognito.

A JWT authorizer validates configured token claims and scopes.

Typical token information includes:

* Issuer.
* Audience.
* Expiration.
* Subject.
* Scopes.

### 🖆 JWT Authorization

A JSON Web Token is a compact token format used to represent claims.

A typical JWT has three parts:

```text
header.payload.signature
```

The API Gateway JWT authorizer validates the token according to its configured issuer and audience requirements.

For HTTP APIs, route authorization scopes can be used to restrict access to specific operations.

### 🖆 Authorization Comparison

| Mechanism | Typical Use |
|---|---|
| IAM | AWS identity-based access |
| Lambda authorizer | Custom authorization logic |
| JWT authorizer | Token-based authorization for HTTP APIs |
| Cognito user pool authorizer | Cognito-based authorization for REST APIs |

Use the mechanism that matches the identity architecture and API type.

# 🗁 API Keys and Usage Plans

### 🖆 What Is an API Key?

An API key is a value that can identify a calling application or client for API management purposes.

For REST APIs, API keys can be associated with usage plans.

They are commonly used for:

* Usage tracking.
* Client identification.
* Usage plan association.
* Configured throttling and quota management.

An API key is not a replacement for user authentication or authorization.

Do not use an API key alone to protect sensitive business operations.

### 🖆 Usage Plans

A REST API usage plan defines how an API key can access configured API stages and methods.

Usage plans can specify:

* Associated API stages.
* Throttling limits.
* Quota limits.
* API key associations.

### 🖆 Throttling

Throttling controls the rate at which requests are accepted.

API Gateway supports configured throttling at different levels, including account-level, stage-level, method-level, and usage-plan-level controls where applicable.

Two important concepts are:

**Rate**

The target request rate over time.

**Burst**

The temporary capacity for short-lived request spikes.

Throttling limits are not absolute guarantees of request acceptance. API Gateway uses token-bucket-style throttling behavior and may return HTTP `429 Too Many Requests` when limits are exceeded.

### 🖆 Quotas

A quota limits the number of requests allowed during a configured period.

For example:

```text
10000 requests per month
```

Quotas are useful for managing consumption by identified API clients.

Usage-plan quotas and throttling are best-effort controls and should not be treated as hard cost or security boundaries.

# 🗁 Request Validation and Transformation

### 🖆 Request Validation

Request validation checks incoming requests before they reach the backend.

REST APIs support request validation configuration for selected request parameters and request bodies.

Validation can check:

* Required path parameters.
* Required query parameters.
* Required headers.
* Request body structure through configured models.

For example, a create-user request may require:

```json
{
  "name": "Muhammad",
  "email": "user@example.com"
}
```

An invalid request can be rejected before backend execution.

### 🖆 Request Transformation

Request transformation modifies an incoming request before sending it to the backend.

Possible transformations include:

* Renaming fields.
* Converting data formats.
* Adding integration parameters.
* Extracting path values.
* Mapping headers.
* Creating a backend-specific payload.

REST APIs provide advanced mapping template capabilities.

HTTP APIs provide a more limited transformation model.

### 🖆 Response Transformation

Response transformation modifies the backend response before returning it to the client.

For example, a backend might return:

```json
{
  "internalUserId": 1001,
  "fullName": "Muhammad Iqbal",
  "internalStatus": "ACTIVE"
}
```

The public API might expose:

```json
{
  "id": 1001,
  "name": "Muhammad Iqbal",
  "status": "active"
}
```

Keep public API contracts independent of internal database and service implementation details.

# 🗁 CORS Configuration

### 🖆 What Is CORS?

Cross-Origin Resource Sharing (CORS) is a browser security mechanism that controls whether a web application can access resources from a different origin.

An origin consists of:

* Scheme.
* Host.
* Port.

For example:

```text
Frontend:
https://app.example.com

API:
https://api.example.com
```

These are different origins.

The browser may send a preflight `OPTIONS` request to determine whether the API permits the requested cross-origin operation.

### 🖆 CORS Headers

Common CORS response headers include:

```http
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Methods: GET, POST, PUT, DELETE
Access-Control-Allow-Headers: Content-Type, Authorization
Access-Control-Allow-Credentials: true
```

### 🖆 CORS Preflight Flow

```mermaid
sequenceDiagram
    participant B as Browser
    participant A as API Gateway
    participant F as Backend

    B->>A: OPTIONS Preflight
    A-->>B: CORS Permission Headers
    B->>A: Actual HTTP Request
    A->>F: Forward Request
    F-->>A: Backend Response
    A-->>B: Response with CORS Headers
```

### 🖆 Configuring CORS

For HTTP APIs, CORS can be configured through the API configuration.

For REST APIs, CORS commonly requires appropriate handling of preflight requests and response headers.

Important considerations:

* Allow only trusted origins where practical.
* Configure permitted methods.
* Configure permitted headers.
* Handle preflight requests.
* Ensure error responses also include the required CORS headers.
* Do not combine wildcard origins with credentialed browser requests.

CORS is enforced by browsers. It is not a substitute for API authentication or authorization.

# 🗁 Custom Domain Names

### 🖆 What Is a Custom Domain?

By default, API Gateway provides an AWS-managed endpoint.

A custom domain allows clients to use a domain name controlled by your organization.

Example:

```text
Default API endpoint:
https://abc123.execute-api.region.amazonaws.com

Custom domain:
https://api.example.com
```

### 🖆 Custom Domain Requirements

Typical configuration includes:

* A registered or controlled domain.
* An ACM certificate in the required AWS Region.
* An API Gateway custom domain.
* API mapping or base path mapping.
* DNS configuration.

Regional and edge-optimized REST API custom domains have different certificate Region requirements.

For a Regional API Gateway custom domain, the ACM certificate must be in the same Region as the API.

For an edge-optimized REST API custom domain, the certificate is generally provisioned in `us-east-1`.

### 🖆 Custom Domain Architecture

```mermaid
flowchart TD
    A[Client] --> B[api.example.com]
    B --> C[DNS Record]
    C --> D[API Gateway Custom Domain]
    D --> E[API Mapping]
    E --> F[Production Stage]
    F --> G[Backend Integration]
```

### 🖆 DNS Configuration

A DNS record must direct the custom hostname to the API Gateway domain target.

When using Amazon Route 53, an Alias record can be used where supported.

For an external DNS provider, configure the appropriate record according to the API Gateway custom domain target and DNS provider capabilities.

# 🗁 API Gateway Security

### 🖆 Resource Policies

REST APIs can use resource policies to control which principals, accounts, or network sources can invoke an API.

Resource policies can restrict access based on conditions such as:

* AWS account.
* IAM principal.
* Source IP address.
* VPC endpoint.
* Other supported IAM policy conditions.

### 🖆 Private APIs

REST APIs can be configured as private APIs that are accessible through an Amazon VPC interface endpoint for API Gateway.

A private API can be used for internal applications that should not be publicly accessible.

Typical architecture:

```mermaid
flowchart TD
    A[Private Application] --> B[VPC]
    B --> C[Interface VPC Endpoint]
    C --> D[Private API Gateway]
    D --> E[Private Backend]
```

Private API access requires appropriate endpoint configuration, resource policies, and network connectivity.

### 🖆 TLS and HTTPS

Use HTTPS for API communication.

API Gateway supports TLS for its public endpoints and custom domain configurations.

For custom domains, configure an appropriate ACM certificate.

### 🖆 Security Best Practices

* Require authentication for protected operations.
* Apply authorization at the appropriate route or method level.
* Use least-privilege IAM permissions.
* Validate incoming data.
* Restrict CORS origins.
* Configure throttling.
* Avoid exposing sensitive backend information.
* Protect secrets outside source code.
* Enable access logging.
* Monitor unusual traffic.
* Use private APIs when internal-only access is required.

# 🗁 API Gateway Monitoring and Logging

### 🖆 Amazon CloudWatch Metrics

API Gateway publishes metrics to CloudWatch.

Important metrics include:

| Metric | Description |
|---|---|
| Count | Number of API requests |
| Latency | Total API request latency |
| IntegrationLatency | Time spent waiting for the backend integration |
| 4XXError | Client-side error responses |
| 5XXError | Server-side error responses |
| CacheHitCount | Number of requests served from cache where caching is enabled |
| CacheMissCount | Number of requests not served from cache where caching is enabled |

Metric availability varies by API type and configuration.

### 🖆 API Latency vs Integration Latency

API latency represents the time API Gateway takes to process a request and return a response.

Integration latency measures the time spent waiting for the backend integration.

The difference can help identify whether delay is primarily within API Gateway processing or backend execution.

For example:

```text
API Latency:
500 ms

Integration Latency:
420 ms
```

The backend integration accounts for a substantial portion of the overall latency in this example.

### 🖆 Access Logging

Access logs record information about API requests.

A log format can include:

* Request ID.
* Source IP.
* HTTP method.
* Route or resource path.
* Status code.
* Response latency.
* User identity information where available.

Example conceptual JSON log:

```json
{
  "requestId": "request-123",
  "sourceIp": "203.0.113.10",
  "httpMethod": "GET",
  "path": "/users/1001",
  "status": "200",
  "responseLatency": "120"
}
```

The actual log format depends on the API type and configured access-log variables.

### 🖆 Execution Logging

REST APIs support execution logging that can provide additional information about request processing.

Use appropriate logging levels and avoid logging sensitive request or response data.

### 🖆 AWS X-Ray

API Gateway can integrate with AWS X-Ray for supported API configurations.

Tracing can help identify latency and failures across distributed requests.

Example:

```mermaid
flowchart LR
    A[Client] --> B[API Gateway]
    B --> C[Lambda]
    C --> D[DynamoDB]
    C --> E[External Service]
```

Tracing helps correlate the request path across application components.

# 🗁 API Gateway Caching

### 🖆 What Is API Caching?

API caching stores selected backend responses so that repeated requests can be served without invoking the backend every time.

API Gateway caching is a REST API feature.

It can help:

* Reduce backend workload.
* Improve response latency.
* Reduce repeated database queries.
* Handle frequently requested data efficiently.

### 🖆 Cache Behavior

```mermaid
flowchart TD
    A[Client Request] --> B[API Gateway]
    B --> C{Cache Hit?}
    C -->|Yes| D[Return Cached Response]
    C -->|No| E[Call Backend]
    E --> F[Receive Response]
    F --> G[Store Response in Cache]
    G --> H[Return Response]
```

### 🖆 Cache Configuration

Important settings include:

* Cache cluster size.
* Cache TTL.
* Cache key parameters.
* Encryption at rest where supported.
* Cache enablement at stage or method level.

Caching must be designed carefully for user-specific and authorization-sensitive data.

Avoid sharing cached responses across users when the response contains private information.

# 🗁 API Gateway Pricing

### 🖆 Pricing Components

API Gateway pricing depends on:

* API type.
* Number of API requests.
* Data transfer.
* Caching configuration.
* Additional features.
* AWS Region.

WebSocket APIs have pricing considerations related to connection duration and message usage.

Exact prices vary by Region and service configuration.

Consult the current AWS API Gateway pricing page before estimating production costs.

### 🖆 Cost Optimization

* Choose HTTP APIs when their feature set is sufficient.
* Avoid unnecessary API requests.
* Use caching where appropriate.
* Optimize backend processing.
* Reduce unnecessary data transfer.
* Monitor usage and throttling.
* Remove unused APIs and stages.
* Review WebSocket connection and message usage.
* Use suitable request batching in application designs where appropriate.

# 🗁 Managing API Gateway Using AWS Console

### 🖆 Create an HTTP API

1. Open the AWS Management Console.
2. Navigate to API Gateway.
3. Select **Create API**.
4. Choose **HTTP API**.
5. Add an integration.
6. Select a Lambda function or HTTP backend.
7. Configure the API routes.
8. Configure authorization if required.
9. Configure the stage.
10. Review and create the API.
11. Copy the API endpoint.
12. Send a test request.

### 🖆 Create a REST API

1. Open API Gateway.
2. Select **Create API**.
3. Choose **REST API**.
4. Select the required endpoint type.
5. Create resources.
6. Add HTTP methods.
7. Configure integrations.
8. Configure authorization.
9. Configure request validation if needed.
10. Deploy the API to a stage.
11. Test the endpoint.

### 🖆 Create a WebSocket API

1. Open API Gateway.
2. Select **Create API**.
3. Choose **WebSocket API**.
4. Configure the route selection expression.
5. Create `$connect`.
6. Create `$disconnect`.
7. Create `$default` or custom routes.
8. Configure integrations.
9. Deploy to a stage.
10. Connect using a WebSocket client.

# 🗁 Managing API Gateway Using AWS CLI

### 🖆 Configure AWS CLI

```bash
aws configure
```

Verify the active identity:

```bash
aws sts get-caller-identity
```

### 🖆 List REST APIs

```bash
aws apigateway get-rest-apis
```

### 🖆 Create a REST API

```bash
aws apigateway create-rest-api \
  --name user-management-api \
  --description "User management REST API" \
  --endpoint-configuration types=REGIONAL
```

### 🖆 Get REST API Resources

```bash
aws apigateway get-resources \
  --rest-api-id API_ID
```

### 🖆 Create a Resource

```bash
aws apigateway create-resource \
  --rest-api-id API_ID \
  --parent-id ROOT_RESOURCE_ID \
  --path-part users
```

### 🖆 Create an HTTP Method

```bash
aws apigateway put-method \
  --rest-api-id API_ID \
  --resource-id RESOURCE_ID \
  --http-method GET \
  --authorization-type NONE
```

This example uses no authorization for demonstration. Production endpoints should use an appropriate authorization configuration.

### 🖆 Configure Lambda Integration

```bash
aws apigateway put-integration \
  --rest-api-id API_ID \
  --resource-id RESOURCE_ID \
  --http-method GET \
  --type AWS_PROXY \
  --integration-http-method POST \
  --uri "arn:aws:apigateway:REGION:lambda:path/2015-03-31/functions/LAMBDA_FUNCTION_ARN/invocations"
```

### 🖆 Allow API Gateway to Invoke Lambda

```bash
aws lambda add-permission \
  --function-name get-users \
  --statement-id AllowApiGatewayInvoke \
  --action lambda:InvokeFunction \
  --principal apigateway.amazonaws.com \
  --source-arn "arn:aws:execute-api:REGION:ACCOUNT_ID:API_ID/*/GET/users"
```

### 🖆 Deploy a REST API

```bash
aws apigateway create-deployment \
  --rest-api-id API_ID \
  --stage-name production
```

### 🖆 List API Gateway Stages

```bash
aws apigateway get-stages \
  --rest-api-id API_ID
```

### 🖆 Delete a REST API

```bash
aws apigateway delete-rest-api \
  --rest-api-id API_ID
```

Deletion is permanent for the selected API resource. Confirm the API identifier before running this command.

### 🖆 HTTP API CLI Commands

HTTP APIs use the API Gateway V2 CLI namespace:

```bash
aws apigatewayv2 get-apis
```

Create an HTTP API:

```bash
aws apigatewayv2 create-api \
  --name user-management-http-api \
  --protocol-type HTTP
```

List routes:

```bash
aws apigatewayv2 get-routes \
  --api-id API_ID
```

List integrations:

```bash
aws apigatewayv2 get-integrations \
  --api-id API_ID
```

List stages:

```bash
aws apigatewayv2 get-stages \
  --api-id API_ID
```

# 🗁 Practical API Gateway Project

### 🖆 Project: Build a Serverless User Management API

Create a serverless API using:

* Amazon API Gateway.
* AWS Lambda.
* Amazon DynamoDB.
* AWS IAM.
* Amazon CloudWatch.

### 🖆 Architecture

```mermaid
flowchart TD
    A[Frontend Application] --> B[Amazon API Gateway]
    B --> C[Authorization]
    C --> D[Lambda Functions]
    D --> E[Amazon DynamoDB]
    D --> F[CloudWatch Logs]
    F --> G[Monitoring and Alarms]
```

### 🖆 API Endpoints

Create the following endpoints:

| Method | Endpoint | Description |
|---|---|---|
| GET | `/users` | List users |
| GET | `/users/{id}` | Retrieve a user |
| POST | `/users` | Create a user |
| PUT | `/users/{id}` | Replace a user |
| PATCH | `/users/{id}` | Partially update a user |
| DELETE | `/users/{id}` | Delete a user |

### 🖆 DynamoDB Table

Create a table:

```text
Table:
Users

Partition Key:
id
```

Example item:

```json
{
  "id": "USR-1001",
  "name": "Muhammad",
  "email": "user@example.com",
  "status": "active"
}
```

### 🖆 Lambda Functions

Create individual functions or a shared function with route-based dispatch.

Example:

```text
get-users
get-user
create-user
update-user
delete-user
```

Each function should:

* Validate input.
* Apply business rules.
* Interact with DynamoDB.
* Handle errors.
* Return a suitable HTTP response.

### 🖆 Configure API Gateway

1. Create an HTTP API.
2. Add a Lambda integration.
3. Create the required routes.
4. Configure the integration for each route.
5. Configure JWT or another appropriate authorization mechanism.
6. Configure CORS for the frontend origin.
7. Configure the production stage.
8. Deploy the API.
9. Test each endpoint.

### 🖆 Example Request

Create a user:

```http
POST /users
Content-Type: application/json
```

Request body:

```json
{
  "name": "Muhammad",
  "email": "user@example.com"
}
```

Expected response:

```json
{
  "message": "User created successfully",
  "user": {
    "id": "USR-1001",
    "name": "Muhammad",
    "email": "user@example.com"
  }
}
```

The identifier and response data should be generated by the application rather than hardcoded.

### 🖆 Testing Requirements

Test:

* Successful requests.
* Invalid request bodies.
* Missing required parameters.
* Unauthorized requests.
* Forbidden requests.
* Missing resources.
* Backend errors.
* CORS preflight requests.
* High request volume.
* Throttling behavior.

# 🗁 API Gateway Troubleshooting

### 🖆 HTTP 403 Forbidden

Possible causes:

* Missing authorization.
* Invalid IAM signature.
* Resource policy denies access.
* API key is missing or invalid where required.
* Private API endpoint is accessed through an incorrect network path.
* Custom domain or API mapping is incorrect.

Inspect authorization configuration, resource policies, API keys, and endpoint mappings.

### 🖆 HTTP 404 Not Found

Possible causes:

* Incorrect API URL.
* Missing route or resource.
* Incorrect HTTP method.
* Incorrect stage name.
* Missing custom-domain API mapping.

Verify the route, method, stage, and request path.

### 🖆 HTTP 429 Too Many Requests

Possible causes:

* API throttling limits reached.
* Usage-plan throttling reached.
* Account-level API Gateway throttling.
* Sudden traffic spike.

Review throttling settings and CloudWatch metrics.

### 🖆 HTTP 500 Internal Server Error

Possible causes:

* Backend integration failure.
* Lambda execution error.
* Incorrect integration configuration.
* Backend response mapping issue.
* Missing required permissions.

Inspect API Gateway logs and backend logs.

### 🖆 HTTP 502 Bad Gateway

Possible causes:

* Lambda returns an invalid proxy response.
* Integration response cannot be processed.
* Backend returns an unexpected response.
* The integration fails.

A Lambda proxy response should have a valid structure.

Example:

```javascript
return {
    statusCode: 200,
    headers: {
        "content-type": "application/json"
    },
    body: JSON.stringify({
        message: "Success"
    })
};
```

The `body` property should be a string for the standard Lambda proxy response format.

### 🖆 CORS Errors

Possible causes:

* Incorrect allowed origin.
* Missing allowed method.
* Missing allowed header.
* Preflight request not handled.
* Error response missing CORS headers.
* Credential configuration conflicts with wildcard origins.

Inspect the browser's network tab and verify the response headers.

### 🖆 High API Latency

Possible causes:

* Slow Lambda execution.
* Database latency.
* External API delay.
* Cold-start initialization.
* Network overhead.
* Request transformation overhead.

Compare API Gateway latency with integration latency and inspect backend traces.

# 🗁 API Gateway Best Practices

### 🖆 API Design

* Use consistent resource naming.
* Follow HTTP method semantics.
* Return appropriate status codes.
* Use consistent error response formats.
* Design stable request and response schemas.
* Avoid exposing internal implementation details.
* Document API contracts.
* Introduce versioning when breaking changes are required.

### 🖆 Security

* Use suitable authorization mechanisms.
* Apply least-privilege IAM permissions.
* Validate incoming requests.
* Restrict CORS origins.
* Configure resource policies where appropriate.
* Protect API credentials.
* Avoid relying on API keys as user authentication.
* Use HTTPS.
* Monitor suspicious traffic.

### 🖆 Performance

* Choose HTTP APIs when their features are sufficient.
* Use REST API caching when appropriate.
* Optimize Lambda execution.
* Reduce unnecessary backend requests.
* Avoid excessive payload sizes.
* Monitor integration latency.
* Use suitable throttling settings.

### 🖆 Reliability

* Configure backend timeouts appropriately.
* Design retry behavior carefully.
* Handle duplicate requests safely.
* Monitor 4XX and 5XX errors.
* Use separate deployment stages.
* Test failure scenarios.
* Keep API and backend configuration synchronized.

### 🖆 Operations

* Enable access logging.
* Monitor CloudWatch metrics.
* Use tracing where appropriate.
* Automate API deployment.
* Maintain separate environments.
* Document routes and integrations.
* Review API usage and costs.
* Remove unused stages and APIs.

# 🗁 Practical Exercises

### 🖆 Exercise: Create an HTTP API

Create an HTTP API with a Lambda integration.

Requirements:

* Create a Lambda function.
* Create an HTTP API.
* Configure a `GET /health` route.
* Deploy the API.
* Test the endpoint.

### 🖆 Exercise: Create a REST API

Create a REST API with the following resources:

```text
/products
/products/{productId}
```

Configure GET and POST methods.

Deploy the API to a development stage.

### 🖆 Exercise: Configure Authorization

Configure an appropriate authorization mechanism.

Test:

* Valid token.
* Invalid token.
* Expired token.
* Missing token.
* Insufficient permissions.

### 🖆 Exercise: Configure CORS

Create a frontend application hosted on a different origin.

Configure CORS so the frontend can call the API.

Test preflight requests and actual HTTP requests.

### 🖆 Exercise: Configure Custom Domain

Create a custom domain:

```text
api.example.com
```

Configure an ACM certificate, API mapping, and DNS record.

Test HTTPS access.

### 🖆 Exercise: Configure Monitoring

Enable API access logs and CloudWatch metrics.

Create alarms for:

* High 5XX errors.
* High request latency.
* High request volume.

### 🖆 Exercise: Build a WebSocket API

Create a WebSocket API with:

```text
$connect
$disconnect
$default
sendMessage
```

Use Lambda integrations and a persistent connection-management design.

# 🗁 Knowledge Check

### 🖆 Conceptual Questions

1. What is Amazon API Gateway?
2. Why is API Gateway used in serverless architectures?
3. What are the three primary API Gateway API types?
4. What is the difference between an HTTP API and a REST API?
5. What is a WebSocket API?
6. What is an API resource?
7. What is an API method?
8. What is an API route?
9. What is an integration?
10. What is Lambda proxy integration?
11. What is a deployment?
12. What is an API stage?
13. What is the difference between authentication and authorization?
14. What is a Lambda authorizer?
15. What is JWT authorization?
16. What is an API key?
17. What is a usage plan?
18. What is throttling?
19. What is CORS?
20. What is API Gateway caching?
21. What is a custom domain?
22. What is the difference between API latency and integration latency?
23. What is a private API?
24. Why should API keys not be treated as user authentication?
25. When should you choose a WebSocket API?

### 🖆 Practical Questions

1. Create an HTTP API through the AWS Console.
2. Configure a Lambda integration.
3. Create REST API resources and methods.
4. Deploy a REST API to a stage.
5. Configure a Lambda authorizer.
6. Configure CORS.
7. Create an API Gateway custom domain.
8. Enable access logging.
9. Configure throttling.
10. Test API endpoints using `curl` or an API client.

### 🖆 Scenario-Based Questions

**Scenario: API returns HTTP 502**

How would you determine whether the problem is caused by API Gateway integration configuration or an invalid Lambda proxy response?

**Scenario: Frontend receives a CORS error**

Which response headers and preflight settings would you inspect?

**Scenario: API receives excessive traffic**

How would you apply throttling, monitor request volume, and protect backend services?

**Scenario: API must be accessible only from a private VPC**

Which API endpoint type, VPC endpoint, and resource policy configuration would you consider?

**Scenario: Backend latency increases**

How would you compare API latency with integration latency to isolate the problem?

# 🗁 Summary

Amazon API Gateway is a managed AWS service for creating, securing, deploying, and monitoring APIs.

Key concepts include:

* HTTP APIs, REST APIs, and WebSocket APIs.
* Resources, methods, and routes.
* Lambda, HTTP, and AWS service integrations.
* API stages and deployments.
* IAM, Lambda authorizers, and JWT authorization.
* API keys, usage plans, and throttling.
* Request validation and transformation.
* CORS configuration.
* Custom domains and private APIs.
* CloudWatch metrics, access logs, and tracing.
* API caching and cost optimization.
* AWS Console and CLI management.

API Gateway is an important component of serverless application architecture. Combined with Lambda and services such as DynamoDB, S3, EventBridge, and SQS, it provides a managed way to expose application functionality through secure and scalable APIs.
