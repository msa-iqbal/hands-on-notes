# Cloud Pricing Models

Cloud pricing models define how cloud providers charge customers for computing, storage, networking, databases, and other cloud services.

Unlike traditional infrastructure, where organizations typically purchase hardware before using it, cloud platforms offer different payment options based on resource consumption, capacity reservations, licensing, and service commitments.

Understanding pricing models helps organizations select the most cost-effective infrastructure for their workloads.

The right pricing model depends on:

* Workload duration.
* Resource utilization.
* Traffic patterns.
* Availability requirements.
* Performance requirements.
* Capacity predictability.
* Business commitments.
* Budget constraints.
* Flexibility requirements.

A cloud architect should evaluate both technical requirements and financial implications before selecting a pricing model.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* How cloud pricing works.
* Common cloud pricing models.
* On-demand pricing.
* Pay-as-you-go pricing.
* Reserved capacity pricing.
* Spot and preemptible pricing.
* Savings plans and committed-use discounts.
* Subscription-based pricing.
* Tiered and consumption-based pricing.
* Licensing and software pricing.
* Pricing differences across AWS, Azure, and Google Cloud.
* How to select an appropriate pricing model.

# 🗁 Cloud Pricing Fundamentals

### 🖆 What Is Cloud Pricing?

Cloud pricing is the method a cloud provider uses to calculate charges for the resources and services consumed by a customer.

Cloud providers publish prices for individual services, but the final bill depends on actual usage, selected configurations, location, discounts, and additional charges.

For example, a virtual machine may generate charges based on:

* Instance type.
* Operating system.
* Number of running hours.
* Region.
* CPU and memory capacity.
* Attached storage.
* Network traffic.
* Licensing.
* Applicable discounts.

A simplified cost formula is:

\[
\text{Total Cost} =
\text{Compute} +
\text{Storage} +
\text{Networking} +
\text{Other Services}
\]

Actual cloud bills may also include taxes, support fees, marketplace purchases, credits, and adjustments.

### 🖆 Main Pricing Dimensions

| Dimension | Description |
|---|---|
| Usage | Amount of a resource consumed |
| Duration | How long a resource is used |
| Capacity | Allocated compute or storage capacity |
| Requests | Number of API or service operations |
| Data transfer | Amount of data transferred |
| Region | Geographic location of resources |
| Commitment | Agreement to use resources for a period |
| Licensing | Software or operating system licensing |
| Service tier | Selected performance or service level |

### 🖆 Pricing vs Billing

These concepts are related but different.

| Concept | Meaning |
|---|---|
| Pricing | Rules and rates used to calculate charges |
| Usage | Actual resource consumption |
| Billing | Process of calculating and presenting charges |
| Invoice | Financial document showing payable charges |
| Discount | Reduction applied to eligible charges |
| Credit | Account balance or promotional adjustment |

A pricing model explains how charges are calculated. Billing applies those rules to actual consumption.

# 🗁 Common Cloud Pricing Models

### 🖆 Overview

Cloud providers offer multiple pricing approaches. Some are based on consumption, while others reward predictable usage or long-term commitments.

| Pricing Model | Payment Basis | Typical Use |
|---|---|---|
| On-demand | Actual running time or consumption | Flexible workloads |
| Pay-as-you-go | Measured resource usage | Variable workloads |
| Reserved capacity | Commitment over a defined period | Predictable workloads |
| Spot pricing | Unused provider capacity | Interruptible workloads |
| Savings plans | Eligible usage commitment | Consistent compute consumption |
| Subscription | Fixed recurring fee | SaaS and managed services |
| Tiered pricing | Usage-based pricing tiers | High-volume consumption |
| Per-request pricing | Number of operations | APIs and serverless |
| Per-user pricing | Number of licensed users | SaaS applications |
| Dedicated capacity | Allocated or isolated infrastructure | Specialized workloads |

These models can overlap. For example, a managed service may use subscription pricing for its control plane and consumption pricing for data processing.

# 🗁 On-Demand Pricing

### 🖆 What Is On-Demand Pricing?

On-demand pricing allows customers to use cloud resources without making a long-term capacity commitment.

Customers generally pay for the time or consumption specified by the service's pricing rules.

The exact billing unit varies by service. Compute resources may be billed per second, minute, or hour, while storage is commonly billed by capacity over time.

### 🖆 Characteristics

* No long-term commitment is required.
* Resources can be created when needed.
* Capacity can be increased or decreased.
* Charges depend on the applicable usage unit.
* It is suitable for unpredictable workloads.
* It generally provides less commitment-based savings than eligible long-term plans.

### 🖆 Example

Suppose a virtual machine costs $0.10 per hour.

It runs for 200 hours during a billing period.

\[
200 \times 0.10 = \$20
\]

<text color="secondary" size="xs">Illustrative pricing only; actual provider rates vary.</text>

### 🖆 Advantages

* High flexibility.
* No long-term financial commitment.
* Suitable for temporary environments.
* Easy to scale.
* Useful for experimentation and testing.

### 🖆 Disadvantages

* Can be expensive for continuously running workloads.
* Spending may fluctuate.
* Requires usage monitoring.
* Does not automatically provide commitment-based discounts.

### 🖆 Suitable Workloads

* Development environments.
* Testing infrastructure.
* Temporary deployments.
* Unpredictable traffic.
* Short-term processing.
* Experimental projects.

# 🗁 Pay-as-You-Go Pricing

### 🖆 What Is Pay-as-You-Go?

Pay-as-you-go is a consumption-based pricing approach in which customers are charged according to the resources or services they consume.

It reduces the need to purchase infrastructure in advance.

Examples include:

* Compute runtime.
* Storage consumption.
* Database operations.
* API requests.
* Data processing.
* Network transfer.
* Serverless execution.

On-demand compute is one common form of pay-as-you-go pricing, although the terms are not interchangeable in every provider's pricing documentation.

### 🖆 How Pay-as-You-Go Works

```mermaid
flowchart TD
    A["Create Cloud Resource"] --> B["Consume Cloud Service"]
    B --> C["Provider Measures Usage"]
    C --> D["Apply Pricing Rules"]
    D --> E["Calculate Charges"]
    E --> F["Generate Billing Records"]
    F --> G["Customer Pays for Consumption"]
```

### 🖆 Example: Storage Consumption

Assume an object storage service costs $0.02 per GB-month.

If an application stores 500 GB for a full month:

\[
500 \times 0.02 = \$10
\]

Additional request, retrieval, replication, and data transfer charges may apply.

### 🖆 Advantages

* No large upfront infrastructure purchase.
* Costs can follow actual demand.
* Suitable for variable workloads.
* Enables rapid experimentation.
* Supports gradual application growth.

### 🖆 Disadvantages

* Consumption can increase unexpectedly.
* Forecasting requires reliable usage data.
* High-volume workloads may become expensive.
* Additional service operations can introduce hidden costs.

# 🗁 Reserved Capacity Pricing

### 🖆 What Is Reserved Capacity?

Reserved capacity pricing provides discounted rates or capacity benefits in exchange for committing to specific usage or capacity over a defined period.

The exact commitment structure depends on the cloud provider and service.

Some reservations provide a billing discount. Others reserve actual capacity or provide both financial and capacity benefits.

### 🖆 Characteristics

* A defined commitment period.
* Potentially lower cost than on-demand pricing.
* Eligibility restrictions.
* Configuration or region requirements.
* Possible upfront, partial-upfront, or no-upfront payment options.
* Limited flexibility depending on the product.

### 🖆 Example

Assume a workload costs $100 per month under an eligible on-demand rate.

A qualifying commitment provides a 30% discount.

\[
100 \times (1 - 0.30) = \$70
\]

Monthly savings:

\[
100 - 70 = \$30
\]

For 12 months:

\[
30 \times 12 = \$360
\]

<text color="secondary" size="xs">Illustrative calculation; actual reservation terms and discounts vary.</text>

### 🖆 Advantages

* Lower effective pricing for predictable workloads.
* Better long-term cost planning.
* Potential capacity assurance where supported.
* Suitable for stable production systems.

### 🖆 Disadvantages

* Commitment may continue even when demand decreases.
* Eligibility may depend on resource configuration.
* Changes or cancellations may be restricted.
* Incorrect forecasts can eliminate expected savings.

### 🖆 Suitable Workloads

* Production databases.
* Stable virtual machine workloads.
* Persistent application servers.
* Predictable enterprise systems.
* Long-running infrastructure.

# 🗁 Spot Pricing

### 🖆 What Is Spot Pricing?

Spot pricing allows customers to use a cloud provider's unused compute capacity at a significantly reduced price compared with standard on-demand rates.

The provider can reclaim this capacity when it is needed elsewhere.

Spot resources are therefore interruptible.

Different providers use different names and interruption mechanisms, including AWS Spot Instances, Azure Spot Virtual Machines, and Google Cloud Spot VMs.

### 🖆 Characteristics

* Uses excess provider capacity.
* Can offer substantial discounts.
* Capacity is not guaranteed.
* Resources may be interrupted.
* Suitable workloads must tolerate interruption.
* Pricing and availability vary.

### 🖆 Spot Pricing Architecture

```mermaid
flowchart TD
    A["Workload Submitted"] --> B["Request Spot Capacity"]
    B --> C{"Capacity Available?"}
    C -->|Yes| D["Start Spot Resource"]
    C -->|No| E["Wait or Use Alternative"]
    D --> F["Execute Workload"]
    F --> G{"Interruption Notice?"}
    G -->|No| F
    G -->|Yes| H["Save Checkpoint"]
    H --> I["Release or Requeue Work"]
    I --> B
```

### 🖆 Suitable Workloads

* Batch processing.
* Data transformation.
* Rendering.
* Scientific computation.
* Machine learning training.
* Distributed processing.
* Stateless worker fleets.
* CI/CD jobs that can be retried.

### 🖆 Unsuitable Workloads

* Single-instance critical databases.
* Non-redundant production systems.
* Applications that cannot recover from interruption.
* Jobs that cannot checkpoint or restart.
* Workloads requiring guaranteed continuous capacity.

### 🖆 Interruption Handling

Applications using spot resources should be designed to handle interruptions.

Recommended techniques include:

* Checkpointing.
* Persistent external storage.
* Queue-based processing.
* Automatic retries.
* Multiple availability zones.
* Graceful shutdown.
* Alternative capacity pools.
* Idempotent job execution.

# 🗁 Savings Plans and Commitment Discounts

### 🖆 What Are Savings Plans?

Savings plans provide discounted pricing in exchange for committing to a specified amount of eligible usage over a defined period.

They can be more flexible than some traditional reservations, depending on the provider and product.

### 🖆 AWS Savings Plans

AWS offers several Savings Plans types, including:

* Compute Savings Plans.
* EC2 Instance Savings Plans.

Compute Savings Plans generally provide broader eligible compute usage flexibility than EC2 Instance Savings Plans.

The commitment is typically expressed as an hourly spending amount over a one-year or three-year term.

### 🖆 Azure Savings Plan for Compute

Azure Savings Plan for Compute offers discounted eligible compute usage in exchange for committing to an hourly spending amount for a defined period.

It provides flexibility across eligible compute services, subject to product rules.

### 🖆 Google Cloud Committed Use Discounts

Google Cloud offers Committed Use Discounts for eligible resource consumption.

Depending on the service and commitment type, discounts may apply to specified resource usage or spending commitments.

### 🖆 Commitment Selection

Before purchasing a commitment:

1. Analyze historical usage.
2. Identify stable workloads.
3. Review future capacity plans.
4. Compare eligible pricing options.
5. Calculate expected utilization.
6. Evaluate flexibility requirements.
7. Estimate potential savings.
8. Review commitment terms.
9. Monitor utilization after purchase.

# 🗁 Subscription-Based Pricing

### 🖆 What Is Subscription Pricing?

Subscription pricing charges customers a recurring fee for access to a service or a defined set of capabilities.

The subscription may be billed monthly or annually.

Common examples include:

* Software-as-a-Service applications.
* Enterprise productivity platforms.
* Managed security services.
* Monitoring platforms.
* Developer tools.
* Commercial software products.

### 🖆 Common Subscription Structures

| Structure | Description |
|---|---|
| Monthly subscription | Recurring monthly payment |
| Annual subscription | Payment or commitment for one year |
| Per-user subscription | Charge based on licensed users |
| Feature-based subscription | Charge based on available features |
| Capacity subscription | Charge for a defined capacity tier |
| Enterprise subscription | Negotiated organizational agreement |

### 🖆 Advantages

* Predictable recurring expenses.
* Easier budget planning.
* Access to managed capabilities.
* Reduced infrastructure administration.
* Often includes updates and support.

### 🖆 Disadvantages

* Charges may continue during inactivity.
* User licenses may be underutilized.
* Advanced features may require higher tiers.
* Long-term agreements may limit flexibility.

# 🗁 Tiered Pricing

### 🖆 What Is Tiered Pricing?

Tiered pricing divides consumption into different usage ranges, with different rates applied to each range.

For example, a hypothetical storage service might use:

| Monthly Usage | Rate |
|---|---:|
| First 100 GB | $0.10 per GB |
| Next 400 GB | $0.08 per GB |
| Above 500 GB | $0.05 per GB |

For 700 GB:

\[
(100 \times 0.10) + (400 \times 0.08) + (200 \times 0.05)
\]

\[
= 10 + 32 + 10 = \$52
\]

<text color="secondary" size="xs">Illustrative tier structure only.</text>

### 🖆 Tiered Pricing Characteristics

* Pricing changes across consumption ranges.
* Higher usage may receive lower marginal rates.
* Some tiers use graduated pricing.
* Other tiers apply a single rate to all usage once a threshold is reached.
* Pricing rules must be checked for each service.

### 🖆 Advantages

* May reduce the marginal cost of high consumption.
* Encourages predictable service planning.
* Supports large-scale workloads.

### 🖆 Disadvantages

* Pricing calculations can be complex.
* Thresholds can be misunderstood.
* Actual charges may differ from simple average-rate estimates.

# 🗁 Request-Based and Consumption-Based Pricing

### 🖆 Request-Based Pricing

Some cloud services charge based on the number of requests or operations.

Examples include:

* API requests.
* Object storage operations.
* Database queries.
* Message operations.
* Function invocations.
* Event processing.

A simplified formula is:

\[
\text{Request Cost} =
\text{Number of Requests} \times \text{Rate per Request}
\]

For example, if a hypothetical service charges $0.40 per million requests and receives 5 million requests:

\[
5 \times 0.40 = \$2
\]

Other compute, storage, and data transfer charges may also apply.

### 🖆 Serverless Consumption Pricing

Serverless platforms may charge according to:

* Number of invocations.
* Execution duration.
* Allocated memory.
* CPU consumption.
* Provisioned concurrency.
* Request volume.
* Data transfer.

This allows applications to scale without managing traditional server capacity, but high request volume or inefficient execution can still create significant costs.

# 🗁 Licensing-Based Pricing

### 🖆 What Is Licensing Pricing?

Licensing pricing covers charges for software that runs on cloud infrastructure.

Examples include:

* Commercial operating systems.
* Database engines.
* Enterprise middleware.
* Security software.
* Development tools.
* Third-party marketplace products.

Licensing costs may be included in the resource price or charged separately.

### 🖆 Common Licensing Models

| Model | Description |
|---|---|
| License included | Software license included in service pricing |
| Bring Your Own License | Customer supplies an eligible existing license |
| Per-core licensing | Based on CPU cores |
| Per-user licensing | Based on licensed users |
| Per-instance licensing | Based on deployed instances |
| Subscription licensing | Recurring software license fee |

### 🖆 Licensing Considerations

Before deploying commercial software:

* Review license terms.
* Verify cloud deployment rights.
* Check regional availability.
* Understand minimum core requirements.
* Evaluate license mobility.
* Compare included-license and BYOL costs.
* Track license utilization.

# 🗁 Dedicated and Shared Infrastructure Pricing

### 🖆 Shared Infrastructure

Shared infrastructure allows multiple customers to use the same underlying physical infrastructure while remaining logically isolated.

Examples include many standard virtual machines and managed services.

Advantages:

* Lower entry cost.
* Flexible capacity.
* Simplified infrastructure management.

### 🖆 Dedicated Infrastructure

Dedicated infrastructure provides isolated physical capacity or a dedicated host for a customer.

Examples include:

* Dedicated hosts.
* Dedicated instances.
* Bare-metal servers.
* Dedicated database capacity.

Dedicated infrastructure may be required for:

* Licensing restrictions.
* Regulatory requirements.
* Hardware-level isolation.
* Specialized performance requirements.
* Specific compliance policies.

It may cost more than shared infrastructure.

# 🗁 AWS Pricing Models

### 🖆 Amazon EC2 Pricing Options

Amazon EC2 provides multiple purchasing options.

| Option | Description |
|---|---|
| On-Demand Instances | Pay for eligible compute usage without long-term commitment |
| Savings Plans | Commit to eligible compute usage for discounted pricing |
| Reserved Instances | Obtain eligible discounts through reservation terms |
| Spot Instances | Use spare EC2 capacity at variable discounted prices |
| Dedicated Hosts | Use dedicated physical server capacity |
| Dedicated Instances | Run instances on hardware dedicated to a single customer |

### 🖆 AWS Pricing Calculator

AWS Pricing Calculator estimates the expected cost of AWS architectures.

Official resource:

<https://calculator.aws/>

Typical workflow:

1. Open AWS Pricing Calculator.
2. Select a service.
3. Configure the service.
4. Select the region.
5. Enter expected usage.
6. Review estimated costs.
7. Add other architecture components.
8. Export the estimate.

### 🖆 AWS Cost and Usage Data

AWS billing data can help identify:

* Service expenditure.
* Resource usage.
* Region-based costs.
* Account-level charges.
* Discount application.
* Data transfer expenditure.

AWS Cost Explorer is useful for analyzing historical and forecast costs.

# 🗁 Microsoft Azure Pricing Models

### 🖆 Azure Virtual Machine Pricing Options

Azure provides several purchasing options for compute workloads.

| Option | Description |
|---|---|
| Pay-as-you-go | Pay for eligible resource consumption |
| Reserved VM Instances | Commit to eligible VM usage for a defined term |
| Savings Plan for Compute | Commit to an hourly spending amount for eligible compute |
| Spot Virtual Machines | Use spare capacity with interruption risk |
| Dedicated Host | Use dedicated physical host capacity |

### 🖆 Azure Pricing Calculator

The Azure Pricing Calculator estimates costs for Azure services.

Official resource:

<https://azure.microsoft.com/pricing/calculator/>

Typical workflow:

1. Open the calculator.
2. Select the required services.
3. Choose the region.
4. Configure resource specifications.
5. Enter usage assumptions.
6. Select eligible pricing options.
7. Review the estimate.
8. Export the calculation.

### 🖆 Azure Cost Considerations

When estimating Azure costs, consider:

* Virtual machine size.
* Operating system licensing.
* Managed disks.
* Storage transactions.
* Bandwidth.
* Availability zones.
* Backup services.
* Monitoring.
* Support plans.

# 🗁 Google Cloud Pricing Models

### 🖆 Compute Engine Pricing Options

Google Cloud provides several compute purchasing options.

| Option | Description |
|---|---|
| On-demand pricing | Pay for eligible resource usage |
| Spot VMs | Use spare compute capacity with interruption risk |
| Committed Use Discounts | Receive eligible discounts through commitments |
| Sole-tenant nodes | Use dedicated physical host capacity |

### 🖆 Google Cloud Pricing Calculator

Google Cloud Pricing Calculator estimates the cost of cloud architectures.

Official resource:

<https://cloud.google.com/products/calculator>

Typical workflow:

1. Open the pricing calculator.
2. Add the required cloud products.
3. Select regions.
4. Configure resource capacity.
5. Enter expected usage.
6. Apply eligible pricing assumptions.
7. Review estimated costs.
8. Save or share the estimate.

### 🖆 Google Cloud Cost Considerations

Consider:

* Compute Engine usage.
* Persistent Disk capacity.
* Cloud Storage classes.
* BigQuery storage and queries.
* Network egress.
* Cloud SQL capacity.
* Kubernetes workloads.
* Logging and monitoring.
* Regional pricing differences.

# 🗁 Comparing Cloud Provider Pricing

### 🖆 Pricing Model Comparison

| Model | AWS | Azure | Google Cloud |
|---|---|---|---|
| On-demand | EC2 On-Demand | Pay-as-you-go | On-demand |
| Reserved commitment | Reserved Instances | Reservations | Committed Use Discounts |
| Flexible compute commitment | Savings Plans | Savings Plan for Compute | Service-specific commitments |
| Interruptible compute | Spot Instances | Spot VMs | Spot VMs |
| Dedicated compute | Dedicated Hosts | Dedicated Hosts | Sole-tenant nodes |
| Cost estimation | AWS Pricing Calculator | Azure Pricing Calculator | Google Cloud Pricing Calculator |
| Cost analysis | Cost Explorer | Cost Management | Cloud Billing Reports |

### 🖆 Important Comparison Factors

Do not compare cloud services using only the advertised hourly compute price.

A complete comparison should include:

* CPU architecture.
* Memory.
* Storage type.
* Disk performance.
* Network bandwidth.
* Data transfer.
* Licensing.
* Availability.
* Support.
* Backup requirements.
* Monitoring.
* Operational overhead.
* Applicable discounts.

# 🗁 Choosing the Right Pricing Model

### 🖆 Workload-Based Selection

| Workload | Potential Pricing Choice | Reason |
|---|---|---|
| Temporary development server | On-demand | No long-term commitment |
| Stable production server | Reservation or Savings Plan | Predictable usage |
| Batch processing | Spot | Can tolerate interruption |
| Serverless API | Consumption-based | Charges follow requests and execution |
| Enterprise SaaS | Subscription | Recurring service access |
| Long-running database | Eligible reservation or commitment | Stable capacity requirements |
| Seasonal application | On-demand with selective commitments | Demand changes over time |
| High-volume storage | Tiered or lifecycle-based storage pricing | Storage requirements vary |

These are starting points, not universal rules. Actual selection should account for provider terms, workload characteristics, and total cost.

### 🖆 Decision-Making Framework

```mermaid
flowchart TD
    A["Identify Workload"] --> B{"Is Usage Predictable?"}
    B -->|No| C{"Can Workload Be Interrupted?"}
    B -->|Yes| D{"Is Long-Term Usage Expected?"}
    C -->|Yes| E["Evaluate Spot Pricing"]
    C -->|No| F["Evaluate On-Demand Pricing"]
    D -->|Yes| G["Compare Reservations and Savings Plans"]
    D -->|No| H["Evaluate On-Demand Pricing"]
    E --> I["Compare Total Cost and Reliability"]
    F --> I
    G --> I
    H --> I
    I --> J["Select Suitable Pricing Model"]
```

### 🖆 Total Cost of Ownership

Total Cost of Ownership (TCO) considers the complete cost of operating a solution rather than only the direct cloud resource price.

A simplified model is:

\[
TCO = C_{compute} + C_{storage} + C_{network} + C_{license} + C_{operations}
\]

Additional considerations may include:

* Migration costs.
* Support costs.
* Training.
* Security controls.
* Backup and recovery.
* Monitoring.
* Engineering effort.
* Vendor-specific dependencies.

# 🗁 Practical Labs

### 🖆 Lab: Compare Compute Pricing Models

**Objective:** Compare different pricing options for a hypothetical virtual machine workload.

Assumptions:

* On-demand monthly cost: $100.
* Reservation discount: 30%.
* Savings plan discount: 25%.
* Spot price assumption: $25 per month.
* Required workload duration: one month.

Tasks:

1. Calculate the on-demand cost.
2. Calculate the reservation-based cost.
3. Calculate the savings-plan cost.
4. Compare the spot cost.
5. Identify which options require a commitment.
6. Evaluate interruption risk.
7. Recommend a pricing model for a production workload.
8. Recommend a pricing model for a batch-processing workload.

<text color="secondary" size="xs">All values are illustrative and do not represent actual provider quotations.</text>

### 🖆 Lab: Estimate a Three-Tier Application

**Objective:** Estimate the cloud cost of a simple application.

Architecture:

* Web application server.
* Application API server.
* Managed database.
* Object storage.
* Load balancer.
* Monitoring service.

Tasks:

1. Select a cloud provider.
2. Choose the deployment region.
3. Configure compute resources.
4. Select database capacity.
5. Estimate storage consumption.
6. Estimate network traffic.
7. Include monitoring and backup costs.
8. Compare pricing models.
9. Calculate estimated monthly expenditure.
10. Document assumptions.

### 🖆 Lab: Evaluate Spot Workloads

**Objective:** Design an interruptible batch-processing architecture.

Tasks:

1. Identify a suitable batch-processing workload.
2. Divide the workload into independent jobs.
3. Store job status in persistent storage.
4. Implement checkpointing.
5. Configure retry behavior.
6. Add an alternative compute capacity option.
7. Test interruption recovery.
8. Compare costs with on-demand compute.

# 🗁 Common Pricing Mistakes

### 🖆 Ignoring Additional Charges

A low compute price does not guarantee a low total bill.

Storage, networking, backup, monitoring, and licensing can significantly increase expenditure.

### 🖆 Selecting Commitments Without Usage Analysis

Long-term commitments should be based on stable and eligible usage.

Purchasing excessive reserved capacity can create unnecessary financial obligations.

### 🖆 Using Spot Resources for Critical Workloads

Spot capacity can be interrupted. Workloads must be designed to recover safely.

### 🖆 Ignoring Regional Price Differences

The same service configuration may have different prices across regions.

### 🖆 Misunderstanding Billing Units

Some services charge per hour, second, request, GB-month, transaction, or provisioned capacity unit.

Always verify the service's billing unit.

### 🖆 Comparing Only Compute Prices

A meaningful comparison includes the entire architecture and operational requirements.

# 🗁 Troubleshooting Pricing and Cost Issues

### 🖆 Unexpectedly High Compute Charges

Possible causes:

* Instances running longer than expected.
* Incorrect instance sizes.
* Additional instances created by autoscaling.
* Unused development resources.
* Licensing charges.

Investigation:

1. Review billing by compute service.
2. Compare current and previous periods.
3. Inspect resource inventory.
4. Review instance runtime.
5. Examine autoscaling activity.
6. Verify pricing commitments.
7. Identify unexpected resources.

### 🖆 Unexpected Network Charges

Possible causes:

* Internet egress.
* Cross-region communication.
* Cross-zone traffic.
* NAT gateway processing.
* CDN origin traffic.

Investigation:

1. Review network-related billing categories.
2. Inspect traffic metrics.
3. Identify source and destination regions.
4. Review application data flows.
5. Evaluate CDN and caching.
6. Consider architectural changes.

### 🖆 Commitment Discounts Not Applied

Possible causes:

* Ineligible resource configuration.
* Incorrect region.
* Commitment utilization below expectations.
* Resource usage outside commitment scope.
* Commitment expiration.

Investigation:

1. Review commitment terms.
2. Check eligible resource usage.
3. Inspect utilization reports.
4. Verify billing account configuration.
5. Compare eligible and actual consumption.

# 🗁 Best Practices

### 🖆 Pricing Strategy

* Understand each service's billing unit.
* Estimate costs before deployment.
* Compare multiple pricing options.
* Evaluate total architecture cost.
* Consider regional price differences.
* Review licensing requirements.
* Understand commitment restrictions.

### 🖆 Workload Strategy

* Use on-demand resources for flexible workloads.
* Evaluate commitments for stable workloads.
* Use spot resources for interruption-tolerant jobs.
* Implement retries and checkpointing.
* Review storage lifecycle policies.
* Optimize network data transfer.

### 🖆 Financial Strategy

* Monitor actual usage.
* Review billing reports.
* Forecast future expenditure.
* Track commitment utilization.
* Measure cost per application or transaction.
* Reevaluate pricing decisions as workloads change.

# 🗁 Knowledge Check

### 🖆 Conceptual Questions

1. What is a cloud pricing model?
2. What is the difference between on-demand and pay-as-you-go pricing?
3. What is reserved capacity pricing?
4. How does spot pricing work?
5. Why are spot resources interruptible?
6. What are savings plans?
7. What is subscription-based pricing?
8. How does tiered pricing work?
9. What is request-based pricing?
10. What is licensing-based pricing?
11. What is the difference between shared and dedicated infrastructure?
12. What is Total Cost of Ownership?
13. Which AWS service estimates cloud infrastructure pricing?
14. Which Azure service estimates cloud infrastructure pricing?
15. Which Google Cloud service estimates cloud infrastructure pricing?

### 🖆 Practical Questions

1. Select a pricing model for a continuously running production application.
2. Design an architecture that can safely use spot compute capacity.
3. Compare a reservation and a savings plan for predictable compute usage.
4. Explain how storage and networking affect total cloud cost.
5. Design a pricing comparison for a three-tier web application.
6. Explain how regional pricing can influence cloud architecture.
7. Describe how to validate whether a commitment discount is beneficial.
8. Identify the pricing factors for a managed database.
9. Explain how to estimate serverless application expenditure.
10. Create a pricing strategy for development, testing, and production environments.

### 🖆 Knowledge Check Answers

1. A method used by cloud providers to calculate charges for resource consumption, capacity, or service access.
2. On-demand describes usage without a long-term capacity commitment; pay-as-you-go describes a broader consumption-based payment approach.
3. A pricing arrangement that provides eligible discounts or capacity benefits in exchange for a defined commitment.
4. Customers use spare provider capacity at discounted rates, subject to interruption.
5. Providers may reclaim unused capacity when required.
6. Discounted pricing arrangements based on commitments to eligible usage.
7. A recurring payment for access to a service or defined capabilities.
8. Consumption is divided into usage ranges with different pricing rates.
9. Charges are calculated using the number of operations or requests.
10. Charges for software usage based on license terms and metrics.
11. Shared infrastructure is logically shared among customers; dedicated infrastructure provides isolated physical capacity or hosts.
12. The complete cost of operating a solution, including infrastructure and operational expenses.
13. AWS Pricing Calculator.
14. Azure Pricing Calculator.
15. Google Cloud Pricing Calculator.

# 🗁 Conclusion

Cloud pricing models determine how organizations pay for cloud services.

On-demand pricing provides flexibility, reservations and savings plans can reduce costs for predictable usage, and spot pricing can lower expenses for workloads that tolerate interruption.

Subscription, tiered, request-based, and licensing models address different service requirements.

Selecting the correct pricing model requires understanding workload behavior, usage patterns, reliability requirements, provider terms, and total cost of ownership.

The next topic explores pay-as-you-go billing in greater detail.
