# Reserved Capacity

Reserved capacity is a cloud purchasing approach in which an organization commits to using a defined amount of cloud resources for a specified period in exchange for discounted pricing or guaranteed capacity, depending on the provider and product.

Many cloud workloads run continuously and have predictable resource requirements. Paying standard on-demand rates for these workloads may be more expensive than using an eligible commitment-based pricing option.

Reserved capacity helps organizations reduce long-term infrastructure expenditure by making commitments based on expected resource consumption.

However, commitments introduce financial obligations. Choosing the wrong resource configuration, commitment duration, or purchasing model can create unnecessary costs.

A successful reserved-capacity strategy requires workload analysis, utilization forecasting, pricing comparison, and regular commitment management.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* Reserved capacity fundamentals.
* Reservation and commitment models.
* Reserved capacity vs on-demand pricing.
* Benefits and limitations.
* Commitment duration and payment options.
* AWS Reserved Instances and Savings Plans.
* Azure Reservations and Savings Plans.
* Google Cloud committed use discounts.
* Capacity reservation vs billing discounts.
* Workload eligibility.
* Commitment planning.
* Utilization and coverage.
* Practical purchasing and management exercises.

# 🗁 Reserved Capacity Fundamentals

### 🖆 What Is Reserved Capacity?

Reserved capacity is a purchasing arrangement in which a customer commits to a defined resource capacity or usage level for a specified period.

Depending on the provider and service, the commitment may provide:

* Discounted hourly or usage rates.
* Guaranteed access to capacity.
* Reduced price uncertainty.
* Predictable infrastructure expenditure.
* More efficient long-term cloud purchasing.

The exact benefits depend on the product. A pricing commitment does not automatically guarantee that physical compute capacity will be available.

### 🖆 Why Use Reserved Capacity?

Organizations use reserved capacity when workloads have predictable and sustained resource requirements.

Common examples include:

* Production application servers.
* Managed relational databases.
* Continuous background-processing workloads.
* Stable container infrastructure.
* Enterprise applications.
* Long-running compute workloads.

For these workloads, commitment-based pricing may reduce expenditure compared with paying standard on-demand rates.

### 🖆 Reserved Capacity vs On-Demand

| Aspect | On-Demand | Reserved or Commitment-Based |
|---|---|---|
| Commitment | Usually none | Defined commitment |
| Pricing | Standard usage rates | Eligible discounted rates |
| Flexibility | Generally higher | Depends on commitment terms |
| Workload suitability | Variable workloads | Predictable workloads |
| Financial obligation | Pay for consumption | May require payment for committed usage |
| Planning | Short-term flexibility | Long-term planning |

On-demand purchasing is often appropriate for uncertain or temporary workloads. Commitments are generally more suitable for predictable baseline consumption.

### 🖆 Capacity Reservation vs Billing Discount

These concepts are related but different.

**Capacity reservation**

Reserves access to compute capacity in a specified location or configuration, subject to the provider's reservation terms.

**Billing commitment**

Provides discounted pricing in exchange for a defined usage or financial commitment.

A billing commitment may not guarantee physical capacity.

Some cloud products combine both concepts, while others offer them independently.

### 🖆 Reserved Capacity Lifecycle

```mermaid
flowchart TD
    A["Analyze Workload"] --> B["Measure Baseline Usage"]
    B --> C["Identify Stable Consumption"]
    C --> D["Compare Commitment Options"]
    D --> E["Calculate Potential Savings"]
    E --> F["Review Risks and Terms"]
    F --> G["Purchase Commitment"]
    G --> H["Monitor Utilization"]
    H --> I["Review Coverage and Savings"]
    I --> J["Renew, Modify, or Expire"]
```

# 🗁 Commitment Models

### 🖆 Fixed-Term Commitments

A fixed-term commitment establishes a defined purchasing period.

Common durations include:

* One year.
* Three years.

Longer commitments may provide larger discounts, but they also increase the period during which the organization is financially committed.

Always review the provider's available terms for the specific service.

### 🖆 Payment Options

Providers may offer different payment arrangements.

**No upfront**

The organization makes recurring payments throughout the commitment period.

**Partial upfront**

The organization pays an initial amount and the remaining commitment through recurring payments.

**All upfront**

The organization pays the full commitment amount at the beginning of the term.

Payment options influence cash flow and total expenditure. Compare the complete commitment cost rather than looking only at the hourly or monthly rate.

### 🖆 Resource-Specific Commitments

Some commitment products apply to particular resource configurations.

Examples include:

* A specific VM family.
* A particular database engine.
* A defined compute configuration.
* A specified regional resource.

These commitments may offer limited flexibility when infrastructure requirements change.

### 🖆 Flexible Usage Commitments

Some providers offer commitments based on eligible spending or compute usage rather than a single fixed instance configuration.

They may support different resource families, sizes, or services according to the product's eligibility rules.

Flexibility can make these commitments more suitable for workloads that change over time.

### 🖆 Workload Suitability

| Workload | Commitment Suitability |
|---|---|
| Stable production application | High |
| Continuously running database | High |
| Temporary test environment | Low |
| Unpredictable batch workload | Depends on usage |
| Development environment | Usually low |
| Stable container baseline | Potentially high |
| Seasonal workload | Requires careful analysis |
| Short-lived migration workload | Usually low |

A commitment should cover predictable baseline consumption, not every possible future workload.

# 🗁 AWS Reserved Capacity and Commitments

### 🖆 AWS Reserved Instances

AWS Reserved Instances provide discounted pricing for eligible services in exchange for a commitment.

They are available for supported services and have service-specific rules.

For Amazon EC2, Reserved Instances are billing discounts that apply to eligible instance usage.

Important characteristics include:

* One-year or three-year terms.
* Regional or zonal scope options.
* Standard and Convertible types where supported.
* Payment options.
* Eligibility based on instance attributes and usage.

An EC2 Reserved Instance is not automatically the same as a physical capacity reservation.

### 🖆 Standard Reserved Instances

Standard Reserved Instances generally provide larger discounts in exchange for more limited modification flexibility.

They are suitable when the organization expects its workload configuration to remain stable.

### 🖆 Convertible Reserved Instances

Convertible Reserved Instances provide additional flexibility to exchange eligible reservation attributes under AWS rules.

They can be useful when future instance requirements may change.

Review the applicable exchange conditions before purchasing.

### 🖆 EC2 Savings Plans

AWS Savings Plans offer discounted pricing in exchange for a commitment to a consistent amount of eligible compute usage, measured in dollars per hour.

Common types include:

**Compute Savings Plans**

Provide broader flexibility across eligible compute usage, including supported EC2, Fargate, and Lambda usage.

**EC2 Instance Savings Plans**

Apply to eligible EC2 usage within a selected instance family and region.

Savings Plans are applied automatically to eligible usage according to their terms.

### 🖆 Capacity Reservations in AWS

EC2 On-Demand Capacity Reservations reserve compute capacity for eligible instance configurations in a specific Availability Zone.

Important characteristics:

* Capacity is reserved in a selected Availability Zone.
* Reservations can be created for specific instance attributes.
* They can help address capacity availability requirements.
* They are billed according to their pricing rules.
* They do not automatically provide the same billing discount as Reserved Instances.

Organizations may combine eligible billing discounts with capacity reservations, subject to AWS rules.

### 🖆 AWS Commitment Selection

```mermaid
flowchart TD
    A["Analyze EC2 Workload"] --> B{"Need Guaranteed AZ Capacity?"}
    B -->|Yes| C["Evaluate On-Demand Capacity Reservation"]
    B -->|No| D["Evaluate Usage Commitment"]
    C --> E{"Stable Instance Requirements?"}
    E -->|Yes| F["Consider Reservation with Eligible Discount"]
    E -->|No| G["Use Flexible Capacity Options"]
    D --> H{"Stable EC2 Family and Region?"}
    H -->|Yes| I["Evaluate EC2 Instance Savings Plan"]
    H -->|No| J["Evaluate Compute Savings Plan"]
    F --> K["Monitor Coverage and Utilization"]
    G --> K
    I --> K
    J --> K
```

### 🖆 AWS Cost Explorer

AWS Cost Explorer helps analyze commitment usage and coverage.

Organizations can review:

* Reserved Instance utilization.
* Reserved Instance coverage.
* Savings Plans utilization.
* Savings Plans coverage.
* Historical expenditure.
* Commitment recommendations.

These reports help identify unused commitments and uncovered baseline workloads.

### 🖆 AWS CLI: View Reserved Instances

```bash
aws ec2 describe-reserved-instances \
  --query 'ReservedInstances[*].{
    ID:ReservedInstancesId,
    InstanceType:InstanceType,
    State:State,
    Count:InstanceCount,
    Start:Start,
    End:End
  }'
```

### 🖆 AWS CLI: View Capacity Reservations

```bash
aws ec2 describe-capacity-reservations \
  --query 'CapacityReservations[*].{
    ID:CapacityReservationId,
    InstanceType:InstanceType,
    AZ:AvailabilityZone,
    State:State,
    Available:AvailableInstanceCount
  }'
```

### 🖆 AWS CLI: View Savings Plans

```bash
aws savingsplans describe-savings-plans
```

These commands require appropriate IAM permissions and a configured AWS CLI environment.

# 🗁 Azure Reservations and Savings Plans

### 🖆 Azure Reservations

Azure Reservations provide discounted pricing for eligible resources in exchange for a one-year or three-year commitment.

Supported services and eligible configurations depend on the current Azure reservation catalog.

Examples may include:

* Virtual Machines.
* Azure SQL services.
* Storage-related services.
* Other eligible infrastructure products.

Reservations can provide substantial savings for predictable resource consumption.

### 🖆 Reservation Scope

Azure reservation scope determines where the reservation benefit can be applied.

Common scope options include:

**Shared scope**

The benefit can apply to eligible usage across the supported billing scope.

**Single subscription**

The benefit is limited to eligible usage within a selected subscription.

**Resource group**

Where supported, the benefit can be restricted to a selected resource group.

Scope selection affects how effectively the commitment is utilized.

### 🖆 Azure Savings Plan for Compute

Azure Savings Plan for Compute provides discounted rates for eligible compute usage in exchange for an hourly spending commitment.

It can offer more flexibility than a resource-specific reservation.

The benefit is applied to eligible compute usage according to the product's rules.

### 🖆 Azure Reservations vs Savings Plans

| Aspect | Azure Reservations | Azure Savings Plan for Compute |
|---|---|---|
| Commitment | Eligible resource configuration | Hourly compute spending |
| Flexibility | Depends on reservation type and scope | Broader eligible compute flexibility |
| Duration | Commonly one or three years | Commonly one or three years |
| Suitability | Predictable resource usage | More variable eligible compute usage |
| Benefit application | Eligible reserved usage | Eligible compute spending |

Check the current service-specific terms before purchasing.

### 🖆 Azure Reservation Management

Azure Cost Management and the reservation management experience can help organizations:

* Review existing reservations.
* Monitor utilization.
* Analyze reservation recommendations.
* Identify unused benefits.
* Manage eligible reservation settings.
* Plan renewals.

### 🖆 Azure CLI: List Reservations

Azure reservation management is available through supported Azure management interfaces and APIs.

An illustrative Azure CLI command for listing reservation orders is:

```bash
az reservations reservation-order list
```

For reservation details, use the supported reservation management commands and API versions available in the environment.

# 🗁 Google Cloud Committed Use Discounts

### 🖆 What Are Committed Use Discounts?

Google Cloud Committed Use Discounts (CUDs) provide discounted pricing in exchange for a commitment to use eligible resources or spend a defined amount over a specified period.

Commitment options depend on the service.

They are commonly used for predictable workloads that require sustained cloud capacity.

### 🖆 Resource-Based Commitments

Resource-based commitments are associated with eligible resource usage in a selected region.

Depending on the product, commitments may cover resources such as:

* vCPU.
* Memory.
* Other supported compute resources.

They are useful when infrastructure requirements are stable and can be forecast accurately.

### 🖆 Spend-Based Commitments

Spend-based commitments are based on a defined level of eligible expenditure over a commitment period.

They may offer flexibility across eligible services, subject to the applicable product rules.

### 🖆 Google Cloud Commitment Duration

Common commitment durations include:

* One year.
* Three years.

The discount and financial obligation depend on the selected commitment and service.

### 🖆 Google Cloud Commitment Management

Organizations can use Google Cloud Billing reports and related tools to analyze:

* Commitment utilization.
* Covered usage.
* Uncovered usage.
* Eligible expenditure.
* Commitment expiration.
* Potential savings.

### 🖆 Google Cloud Billing Analysis

Billing export data can help identify stable compute consumption.

Example BigQuery query:

```sql
SELECT
    service.description AS service_name,
    sku.description AS sku_name,
    SUM(cost) AS total_cost
FROM
    `PROJECT_ID.DATASET_ID.BILLING_TABLE`
WHERE
    usage_start_time >= TIMESTAMP_SUB(
        CURRENT_TIMESTAMP(),
        INTERVAL 90 DAY
    )
GROUP BY
    service_name,
    sku_name
ORDER BY
    total_cost DESC;
```

This query provides historical service and SKU expenditure. Additional analysis is required to determine eligible commitment usage and actual savings.

# 🗁 Commitment Planning

### 🖆 Analyze Historical Usage

Review historical usage before making a commitment.

Useful data includes:

* Hourly resource utilization.
* Daily consumption.
* Monthly expenditure.
* Seasonal traffic.
* Autoscaling activity.
* Resource replacement history.
* Deployment plans.
* Business growth forecasts.

A commitment based only on average monthly usage may be too large if the workload experiences significant variation.

### 🖆 Identify Baseline Consumption

Baseline consumption is the amount of resource usage that remains relatively stable over time.

For example:

A production environment uses between 8 and 12 virtual machines during normal operation but scales to 20 during peak traffic.

A commitment covering the stable baseline may be more appropriate than committing to the maximum peak capacity.

### 🖆 Separate Baseline and Variable Usage

```mermaid
flowchart TD
    A["Total Compute Demand"] --> B["Baseline Usage"]
    A --> C["Variable Usage"]
    B --> D["Evaluate Long-Term Commitment"]
    C --> E["Use Flexible On-Demand Capacity"]
    D --> F["Combined Purchasing Strategy"]
    E --> F
```

A mixed purchasing strategy can balance discounts with operational flexibility.

### 🖆 Forecast Future Demand

Consider:

* Expected user growth.
* New application releases.
* Planned migrations.
* Seasonal usage.
* Infrastructure modernization.
* Changes in service architecture.
* Potential workload consolidation.

Avoid committing to capacity that is expected to become obsolete.

### 🖆 Calculate Commitment Requirements

Suppose an organization has the following stable monthly compute expenditure:

| Workload | Monthly On-Demand Cost |
|---|---:|
| Application servers | $600 |
| Background processing | $200 |
| Database compute | $400 |
| **Total** | **$1,200** |

Assume the organization determines that 75% of this consumption is stable.

\[
\text{Stable Baseline} = 1200 \times 0.75
\]

\[
= \$900
\]

A commitment may be evaluated against this $900 monthly baseline, subject to the actual product eligibility and pricing rules.

The remaining consumption should retain suitable flexibility.

# 🗁 Commitment Savings Calculations

### 🖆 Basic Savings Calculation

The basic savings calculation is:

\[
\text{Savings} =
\text{On-Demand Cost} -
\text{Committed Cost}
\]

Example:

* On-demand cost: $1,000.
* Equivalent committed cost: $700.

\[
1000 - 700 = \$300
\]

Estimated savings: $300.

### 🖆 Savings Percentage

\[
\text{Savings Percentage} =
\frac{\text{On-Demand Cost} - \text{Committed Cost}}
{\text{On-Demand Cost}} \times 100
\]

Using the previous example:

\[
\frac{1000-700}{1000}\times100 = 30\%
\]

Estimated savings percentage: 30%.

### 🖆 Commitment Utilization

Commitment utilization measures how much of the purchased commitment is actually used.

\[
\text{Utilization} =
\frac{\text{Used Commitment}}
{\text{Purchased Commitment}} \times 100
\]

Example:

* Purchased commitment: $1,000.
* Used commitment: $850.

\[
\frac{850}{1000}\times100 = 85\%
\]

Utilization: 85%.

Low utilization may indicate an oversized commitment.

### 🖆 Commitment Coverage

Coverage measures how much eligible usage receives the commitment benefit.

\[
\text{Coverage} =
\frac{\text{Eligible Usage Covered}}
{\text{Total Eligible Usage}} \times 100
\]

Example:

* Total eligible usage: $2,000.
* Usage covered by commitment: $1,500.

\[
\frac{1500}{2000}\times100 = 75\%
\]

Coverage: 75%.

Low coverage may indicate that additional commitment could be considered, provided the uncovered usage is stable and eligible.

### 🖆 Commitment Break-Even Analysis

Break-even analysis compares the total commitment cost with the cost of continuing to use on-demand pricing.

Suppose:

* On-demand monthly cost: $100.
* Committed monthly equivalent: $70.
* Commitment period: 12 months.
* Additional one-time commitment charge: $0.

The total committed expenditure is:

\[
70 \times 12 = \$840
\]

The equivalent on-demand expenditure is:

\[
100 \times 12 = \$1200
\]

Potential savings:

\[
1200 - 840 = \$360
\]

This simplified calculation assumes the workload consumes the commitment fully and that the prices remain unchanged.

# 🗁 Risks and Limitations

### 🖆 Underutilized Commitments

An organization may commit to more capacity or spending than it actually consumes.

Consequences include:

* Unused commitment value.
* Reduced financial flexibility.
* Higher effective unit cost.
* Lost savings opportunities.

Mitigation:

* Analyze historical usage.
* Commit to stable baseline demand.
* Review utilization regularly.
* Avoid committing to temporary workloads.

### 🖆 Workload Changes

Application modernization, migrations, and infrastructure changes may reduce the relevance of existing commitments.

For example:

An organization purchases a three-year commitment for a VM family but migrates the application to a managed serverless service six months later.

The original commitment may no longer align with the workload.

### 🖆 Financial Lock-In

Commitments may create financial obligations even when actual consumption decreases.

Review:

* Cancellation conditions.
* Modification options.
* Exchange eligibility.
* Payment schedule.
* Commitment expiration.
* Renewal behavior.

Do not assume that all commitment products are refundable or transferable.

### 🖆 Capacity Mismatch

A commitment may not match the workload's future configuration.

Examples:

* Incorrect region.
* Wrong instance family.
* Wrong database engine.
* Incorrect resource quantity.
* Unsupported service configuration.

Validate the purchasing model and eligibility rules before committing.

### 🖆 Opportunity Cost

Money committed to infrastructure may become unavailable for other business investments.

Evaluate the financial impact of upfront payments and long-term obligations.

### 🖆 Discount vs Total Cost

A high discount does not necessarily mean a good purchasing decision.

For example, a 50% discount on a resource that is not needed still creates unnecessary expenditure.

The correct objective is to minimize total cost for required workload capacity.

# 🗁 Commitment Management

### 🖆 Commitment Inventory

Maintain an inventory of purchased commitments.

Recommended fields:

| Field | Description |
|---|---|
| Commitment ID | Unique commitment reference |
| Provider | AWS, Azure, or Google Cloud |
| Product | Reservation or savings plan type |
| Scope | Region, account, subscription, or eligible usage scope |
| Quantity | Committed capacity or spending |
| Start Date | Commitment start |
| End Date | Commitment expiration |
| Payment Model | Upfront, partial, or recurring |
| Utilization | Percentage of commitment used |
| Coverage | Percentage of eligible usage covered |
| Owner | Responsible team |
| Renewal Decision | Renew, modify, or expire |

### 🖆 Monitor Utilization

Review commitment utilization regularly.

Investigate:

* Low utilization.
* Unexpected workload reductions.
* Expiring commitments.
* Changes in resource eligibility.
* Uncovered baseline consumption.
* Differences between forecast and actual usage.

### 🖆 Monitor Coverage

Coverage analysis helps identify stable workloads that are still receiving standard on-demand pricing.

However, additional commitments should only be purchased after confirming that the usage is predictable and eligible.

### 🖆 Renewal Planning

Before a commitment expires:

1. Review its utilization.
2. Review its coverage.
3. Analyze workload changes.
4. Compare current pricing.
5. Recalculate future demand.
6. Evaluate alternative purchasing models.
7. Obtain approval.
8. Purchase or allow expiration.

Do not automatically renew commitments without reviewing current requirements.

### 🖆 Commitment Review Workflow

```mermaid
flowchart TD
    A["Commitment Inventory"] --> B["Review Utilization"]
    B --> C["Review Coverage"]
    C --> D["Analyze Workload Forecast"]
    D --> E{"Commitment Still Suitable?"}
    E -->|Yes| F["Evaluate Renewal"]
    E -->|No| G["Modify Strategy"]
    F --> H["Compare Pricing"]
    G --> H
    H --> I["Approval"]
    I --> J["Purchase or Expire"]
    J --> K["Monitor Results"]
```

# 🗁 Practical Labs

### 🖆 Lab: Analyze a Stable Workload

**Objective:** Determine whether a workload is suitable for a long-term commitment.

Scenario:

A production environment has the following monthly on-demand expenditure:

| Resource | Monthly Cost |
|---|---:|
| Application compute | $500 |
| Background compute | $200 |
| Database compute | $300 |
| Temporary processing | $150 |

Tasks:

1. Identify stable and variable workloads.
2. Calculate total monthly expenditure.
3. Estimate stable baseline expenditure.
4. Identify resources suitable for commitment pricing.
5. Explain which resources should remain flexible.
6. Document the assumptions.

### 🖆 Lab: Compare On-Demand and Commitment Pricing

**Objective:** Calculate potential savings.

Assumptions:

* On-demand monthly cost: $1,500.
* Committed monthly equivalent: $1,050.
* Commitment duration: 12 months.

Tasks:

1. Calculate monthly savings.
2. Calculate annual on-demand expenditure.
3. Calculate annual committed expenditure.
4. Calculate annual savings.
5. Calculate the savings percentage.
6. Identify assumptions that could invalidate the estimate.

### 🖆 Lab: Calculate Commitment Utilization

**Objective:** Analyze whether a purchased commitment is appropriately sized.

Scenario:

* Purchased commitment: $2,000 per month.
* Actual eligible usage: $1,600 per month.
* Usage covered by the commitment: $1,600.

Tasks:

1. Calculate commitment utilization.
2. Identify the unused commitment value.
3. Explain possible reasons for underutilization.
4. Recommend corrective actions.
5. Describe how workload forecasting could prevent the issue.

### 🖆 Lab: Compare Cloud Provider Commitment Models

**Objective:** Understand purchasing differences across providers.

Tasks:

1. Review AWS Reserved Instances.
2. Review AWS Savings Plans.
3. Review Azure Reservations.
4. Review Azure Savings Plans for Compute.
5. Review Google Cloud Committed Use Discounts.
6. Compare commitment duration.
7. Compare flexibility.
8. Compare payment requirements.
9. Compare resource eligibility.
10. Document the most suitable option for a stable production workload.

Use current provider documentation because product terms and eligibility rules can change.

### 🖆 Lab: Build a Commitment Inventory

**Objective:** Create a spreadsheet for managing cloud commitments.

Include:

* Commitment ID.
* Provider.
* Product type.
* Scope.
* Start date.
* End date.
* Payment model.
* Commitment quantity.
* Monthly equivalent.
* Utilization.
* Coverage.
* Owner.
* Renewal decision.

Add conditional formatting to highlight:

* Low utilization.
* Low coverage.
* Commitments expiring within 90 days.
* Missing ownership information.

### 🖆 Lab: Design a Commitment Purchasing Policy

**Objective:** Establish organizational rules for long-term cloud commitments.

Your policy should define:

1. Minimum historical usage period.
2. Stable baseline calculation.
3. Required utilization target.
4. Approval authority.
5. Maximum commitment duration.
6. Financial review requirements.
7. Commitment ownership.
8. Monitoring frequency.
9. Renewal procedure.
10. Exception handling.

# 🗁 Common Mistakes

### 🖆 Committing to Peak Usage

Purchasing commitments for maximum traffic may leave substantial capacity unused during normal periods.

Use stable baseline demand and retain flexible capacity for peaks.

### 🖆 Ignoring Workload Changes

A workload may be migrated, resized, or replaced during the commitment period.

Include future architecture plans in commitment decisions.

### 🖆 Confusing Capacity and Discounts

A pricing commitment does not automatically reserve physical infrastructure capacity.

Verify the exact product and its capacity guarantees.

### 🖆 Ignoring Payment Terms

A commitment may involve upfront or recurring financial obligations.

Compare the complete cost and cash-flow impact.

### 🖆 Overlooking Eligibility Rules

Commitments apply only to eligible services and usage.

Confirm the region, resource family, service, and scope before purchasing.

### 🖆 Ignoring Utilization

Low commitment utilization can eliminate expected savings.

Monitor utilization and investigate changes in workload demand.

### 🖆 Renewing Automatically

Old commitments may no longer match current architecture or pricing.

Review every renewal decision.

# 🗁 Best Practices

### 🖆 Planning Best Practices

* Analyze historical consumption.
* Identify stable baseline workloads.
* Separate baseline from variable demand.
* Forecast future infrastructure changes.
* Compare commitment products.
* Model total expenditure.
* Evaluate financial obligations.

### 🖆 Purchasing Best Practices

* Start with conservative commitments.
* Confirm product eligibility.
* Select the appropriate scope.
* Compare payment options.
* Review cancellation and modification rules.
* Obtain financial approval.
* Document purchasing assumptions.

### 🖆 Management Best Practices

* Maintain a central commitment inventory.
* Monitor utilization.
* Monitor coverage.
* Review expiration dates.
* Analyze workload changes.
* Avoid unnecessary renewals.
* Track realized savings.

### 🖆 Governance Best Practices

* Assign commitment owners.
* Establish approval policies.
* Set utilization targets.
* Maintain financial records.
* Review commitments periodically.
* Include commitment planning in architecture reviews.
* Coordinate engineering and finance decisions.

# 🗁 Knowledge Check

### 🖆 Conceptual Questions

1. What is reserved capacity?
2. Why do organizations use commitment-based pricing?
3. How does reserved capacity differ from on-demand pricing?
4. What is the difference between a capacity reservation and a billing discount?
5. What are common commitment durations?
6. What are upfront, partial-upfront, and no-upfront payment options?
7. What are AWS Reserved Instances?
8. What is the difference between Standard and Convertible Reserved Instances?
9. What are AWS Savings Plans?
10. How do EC2 Capacity Reservations differ from EC2 Reserved Instances?
11. What are Azure Reservations?
12. What is Azure Savings Plan for Compute?
13. What are Google Cloud Committed Use Discounts?
14. What is baseline consumption?
15. Why should variable workloads be treated differently?
16. What is commitment utilization?
17. What is commitment coverage?
18. What is commitment underutilization?
19. Why should commitments be reviewed before renewal?
20. What risks are associated with long-term financial commitments?

### 🖆 Practical Questions

1. Calculate savings when on-demand expenditure is $1,200 and committed expenditure is $840.
2. Calculate the savings percentage from the previous example.
3. Calculate commitment utilization when $900 of a $1,000 commitment is used.
4. Calculate coverage when $1,500 of $2,000 eligible usage receives a commitment benefit.
5. Identify the stable baseline in a workload that uses 10 instances normally and 20 during peak periods.
6. Create a commitment inventory spreadsheet.
7. Design a commitment renewal workflow.
8. Compare AWS, Azure, and Google Cloud commitment products.
9. Explain why a capacity reservation does not necessarily provide a billing discount.
10. Design a policy for purchasing long-term cloud commitments.

### 🖆 Knowledge Check Answers

1. A purchasing arrangement involving a defined resource or usage commitment for a specified period.
2. To obtain eligible discounts, improve expenditure predictability, and reduce costs for stable workloads.
3. On-demand generally offers greater purchasing flexibility, while commitments provide eligible discounts in exchange for an obligation.
4. A capacity reservation addresses resource availability; a billing discount reduces eligible usage charges.
5. Common durations include one year and three years, depending on the product.
6. They describe whether payment is recurring, partly upfront, or fully upfront.
7. AWS purchasing products that provide discounted pricing for eligible reserved service usage.
8. Standard offers more limited modification flexibility; Convertible allows eligible exchanges under AWS rules.
9. AWS pricing commitments based on eligible compute usage.
10. Capacity Reservations reserve compute capacity in an Availability Zone; Reserved Instances primarily provide billing discounts for eligible usage.
11. Azure purchasing commitments that provide discounts for eligible resources.
12. A commitment-based pricing option for eligible Azure compute usage.
13. Google Cloud pricing discounts for eligible resource or spending commitments.
14. The relatively stable level of resource consumption over time.
15. Variable workloads may not consistently consume committed capacity.
16. The percentage of purchased commitment that is actually used.
17. The percentage of eligible usage covered by a commitment.
18. When actual eligible usage is lower than the purchased commitment.
19. Workloads, architecture, pricing, and business requirements may have changed.
20. Underutilization, financial lock-in, changing workload requirements, and opportunity cost.
21. Savings are $360.
22. Savings percentage is 30%.
23. Utilization is 90%.
24. Coverage is 75%.
25. The normal 10-instance requirement is the initial baseline candidate; peak capacity should be analyzed separately.
26. Include provider, product, scope, quantity, dates, payment, utilization, coverage, owner, and renewal decision.
27. Review utilization, coverage, forecast, pricing, approval, and renewal or expiration.
28. Compare duration, eligibility, flexibility, payment, scope, and expected savings.
29. Capacity availability and billing discounts are separate product benefits.
30. Define historical usage requirements, baseline analysis, approval, duration, ownership, monitoring, and renewal procedures.

# 🗁 Conclusion

Reserved capacity and commitment-based pricing can reduce cloud expenditure for workloads with predictable, sustained resource requirements.

AWS Reserved Instances and Savings Plans, Azure Reservations and Savings Plans for Compute, and Google Cloud Committed Use Discounts provide different ways to obtain eligible pricing benefits.

Successful commitment management depends on understanding the distinction between capacity availability and billing discounts, forecasting stable baseline usage, evaluating financial obligations, and monitoring utilization and coverage.

The best strategy is to commit only to the portion of workload demand that can be confidently predicted while retaining flexibility for changing and variable workloads.
