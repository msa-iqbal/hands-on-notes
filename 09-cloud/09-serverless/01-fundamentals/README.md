# Serverless Fundamentals

Serverless computing is a cloud execution model in which cloud providers manage the underlying infrastructure while developers focus on application code, business logic, and service integration.

This section introduces the fundamental concepts required to understand serverless architecture and its practical applications.

It establishes the foundation for working with Function as a Service (FaaS), event-driven execution, managed runtimes, automatic scaling, and usage-based billing.

# 🗁 Learning Objectives

After completing this section, you should be able to:

* Explain serverless computing and its purpose.
* Understand how serverless execution works.
* Differentiate serverless computing from virtual machines and containers.
* Identify the major characteristics of serverless platforms.
* Explain automatic scaling and elastic resource allocation.
* Understand stateless execution and external state management.
* Describe event-driven application architecture.
* Evaluate the benefits and limitations of serverless computing.
* Identify workloads suitable for serverless platforms.
* Recognize common serverless architectural trade-offs.

# 🗁 Topics Covered

| File | Topic | Description |
|---|---|---|
| `01-serverless-basics.md` | Serverless Basics | Introduction to serverless computing, FaaS, execution models, architecture, providers, and use cases |
| `02-serverless-characteristics.md` | Serverless Characteristics | Infrastructure abstraction, automatic scaling, stateless execution, concurrency, elasticity, and managed runtimes |
| `03-serverless-benefits-and-limitations.md` | Benefits and Limitations | Advantages, technical constraints, cold starts, vendor lock-in, cost considerations, and workload suitability |

# 🗁 Serverless Fundamentals Overview

Serverless computing combines managed infrastructure, event-driven execution, and dynamically allocated resources.

The following diagram illustrates the relationship between its fundamental concepts.

```mermaid
flowchart TD
    A["Serverless Computing"] --> B["Infrastructure Abstraction"]
    A --> C["Execution Models"]
    A --> D["Platform Characteristics"]
    A --> E["Architectural Considerations"]

    B --> F["Provider-Managed Infrastructure"]

    C --> G["Function as a Service"]
    C --> H["Serverless Containers"]
    C --> I["Serverless Databases"]

    D --> J["Automatic Scaling"]
    D --> K["Event-Driven Execution"]
    D --> L["Stateless Processing"]
    D --> M["Usage-Based Billing"]

    E --> N["Benefits"]
    E --> O["Limitations"]
    E --> P["Workload Suitability"]
```

# 🗁 Core Concepts

**Infrastructure Abstraction**

The cloud provider manages the underlying execution infrastructure, reducing the need for developers to administer servers.

**Function as a Service**

FaaS allows developers to deploy individual functions that execute in response to requests, events, or configured triggers.

**Event-Driven Execution**

Application logic executes when an event occurs, such as an HTTP request, file upload, database change, or scheduled event.

**Automatic Scaling**

The platform adjusts execution capacity according to workload demand, subject to configured limits and service quotas.

**Stateless Processing**

Functions should not depend on persistent local execution state. Durable application data belongs in external storage or managed services.

**Usage-Based Billing**

Serverless services commonly charge according to consumption, such as invocations, execution duration, resource allocation, storage, and requests.

# 🗁 Serverless Architecture at a Glance

A typical serverless application uses several managed services.

```mermaid
flowchart TD
    A["Client Application"] --> B["API Gateway"]
    B --> C["Serverless Function"]
    C --> D["Business Logic"]
    D --> E["Managed Database"]
    D --> F["Object Storage"]
    D --> G["External API"]

    H["Event Source"] --> C
    C --> I["Logging and Monitoring"]
```

The architecture separates application logic from infrastructure management and allows individual services to scale independently.

# 🗁 Practical Learning Path

Follow the documents in this order:

1. **Serverless Basics:** Understand the serverless model, its architecture, execution models, and use cases.
2. **Serverless Characteristics:** Explore the operational and architectural properties of serverless platforms.
3. **Benefits and Limitations:** Evaluate serverless advantages, constraints, and workload suitability.

# 🗁 Prerequisites

A basic understanding of the following topics is helpful:

* Cloud computing fundamentals.
* Virtual machines and containers.
* Programming fundamentals.
* HTTP and REST APIs.
* Databases and persistent storage.
* Event-driven programming.
* Basic networking and IAM concepts.

# 🗁 Practical Outcome

After completing this section, you should be able to explain the serverless computing model, describe its core architecture, identify its strengths and limitations, and determine whether a workload is a suitable candidate for serverless execution.

These fundamentals prepare you for the next section, where you will explore serverless functions, their lifecycle, and runtime environments.
