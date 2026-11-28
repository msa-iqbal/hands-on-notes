# Entities in Database Design

An **entity** is a distinct real-world object, person, place, event, or concept about which a database stores information.

Entities represent the things an application needs to track. They form the foundation of data modeling because they help identify what information belongs in a database and how that information should be organized.

For example, an e-commerce application may need to store information about:

* Customers
* Products
* Categories
* Orders
* Payments
* Addresses
* Shipments

Each of these represents a different type of entity.

Understanding entities is the first step toward designing a clear, consistent, and maintainable database schema.

# 🗁 What Is an Entity?

An entity represents something that can be uniquely identified and described using attributes.

Consider a customer:

| Attribute | Example value |
| --- | --- |
| Customer ID | 101 |
| First name | Muhammad |
| Last name | Iqbal |
| Email | <muhammad@example.com> |
| Phone | +8801712345678 |

Here:

* **Entity type:** Customer
* **Entity instance:** The particular customer represented by this information
* **Attributes:** Customer ID, first name, last name, email, and phone

An entity type describes a category of objects. An entity instance represents one specific object belonging to that category.

For example, `Customer` is an entity type, while the customer with ID `101` is an entity instance.

# 🗁 Entity vs. Attribute vs. Entity Instance

These concepts are related but serve different purposes.

| Concept | Meaning | Example |
| --- | --- | --- |
| Entity | A thing the database tracks | Customer |
| Entity type | The definition or category of an entity | Customer |
| Entity instance | One specific occurrence | Customer with ID 101 |
| Attribute | A property describing an entity | Email |
| Attribute value | The actual value of a property | <muhammad@example.com> |

Consider the following representation:

```text
Entity Type: Customer

Entity Instance:
    customer_id: 101
    first_name: Muhammad
    last_name: Iqbal
    email: muhammad@example.com
```

The entity type defines the structure, while each entity instance contains actual data.

# 🗁 Types of Entities

Entities can be classified in different ways depending on their role and identification requirements.

### 🖆 Strong Entities

A **strong entity** can be uniquely identified using its own attributes. It does not depend on another entity for its identity.

For example, a `Customer` entity can have its own primary key:

```text
Customer
-------------------------
customer_id (PK)
first_name
last_name
email
phone
```

The `customer_id` uniquely identifies each customer.

Other examples include:

* Product
* Department
* Employee
* Category
* Supplier

A strong entity can exist independently from other entities at the database design level.

### 🖆 Weak Entities

A **weak entity** cannot be uniquely identified using only its own attributes. Its identification depends on an associated owner entity.

For example, consider an order containing multiple line items.

An order line may have a line number that is unique only within its parent order.

```text
Order
-------------------------
order_id (PK)
customer_id
order_date

OrderItem
-------------------------
order_id (PK, FK)
line_number (PK)
product_id (FK)
quantity
unit_price
```

The primary key of `OrderItem` is a composite key:

```text
(order_id, line_number)
```

The line number alone may not uniquely identify an order item across all orders.

A weak entity typically has:

* An identifying relationship with an owner entity.
* A partial key that distinguishes instances within the owner.
* A key that includes the owner's primary key.

**Important:** Weak entity is a conceptual modeling classification. In relational database implementation, it is commonly represented using a foreign key combined with a partial key or another suitable composite key.

### 🖆 Associative Entities

An **associative entity** represents a relationship between entities, especially when a many-to-many relationship needs to store additional information.

For example, students can enroll in multiple courses, and each course can have multiple students.

Instead of directly representing a many-to-many relationship, introduce an associative entity:

```text
Student
-------------------------
student_id (PK)
name

Course
-------------------------
course_id (PK)
title

Enrollment
-------------------------
student_id (PK, FK)
course_id (PK, FK)
enrollment_date
grade
```

Here, `Enrollment` connects `Student` and `Course`.

It also stores relationship-specific attributes such as:

* Enrollment date
* Grade
* Enrollment status

Associative entities are particularly useful when a relationship has its own attributes or lifecycle.

# 🗁 Identifying Entities in a System

Entity identification begins with understanding the system's requirements.

A practical approach is to examine business requirements and identify the important nouns and concepts.

For example:

> A customer can place multiple orders. Each order contains multiple products. Products belong to categories. Customers can have multiple delivery addresses.

Potential entities include:

* Customer
* Order
* Product
* Category
* Address

However, not every noun should automatically become an entity.

For example:

* `Order date` is likely an attribute of Order.
* `Product price` may be an attribute of Product, depending on pricing requirements.
* `Quantity` is an attribute of an order line.
* `Delivery address` may be a separate entity if it needs independent management and reuse.

The business rules determine whether something should be modeled as an entity, attribute, or relationship.

### 🖆 Questions to Identify an Entity

Ask the following questions when analyzing a requirement:

* Does the system need to store information about this concept?
* Does it have multiple properties?
* Does it need to be identified independently?
* Can multiple instances exist?
* Does it participate in relationships with other concepts?
* Does it have its own lifecycle or business rules?
* Does the application need to query or manage it independently?

A concept that satisfies several of these conditions may be a good candidate for an entity.

# 🗁 Entity Attributes

Attributes describe the properties of an entity.

For example, a `Product` entity might have:

```text
Product
-------------------------
product_id
name
description
price
sku
stock_quantity
created_at
```

Attributes should represent meaningful properties of the entity.

### 🖆 Common Attribute Categories

**Simple attributes**

Cannot be meaningfully divided into smaller components within the data model.

Examples:

* Age
* Quantity
* Status

**Composite attributes**

Can be divided into smaller meaningful components.

For example:

```text
Full Name
    first_name
    middle_name
    last_name
```

An address might contain:

```text
Address
    street
    city
    postal_code
    country
```

In a relational schema, composite attributes are commonly represented as separate columns.

**Single-valued attributes**

Contain one value for each entity instance.

Examples:

* Date of birth
* Email address, when the model allows only one
* Product SKU

**Multivalued attributes**

Can contain multiple values for one entity instance.

For example, a customer may have multiple phone numbers.

A relational design commonly represents these values in a separate table:

```text
Customer
-------------------------
customer_id (PK)
name

CustomerPhone
-------------------------
phone_id (PK)
customer_id (FK)
phone_number
```

**Derived attributes**

Can be calculated from other stored attributes.

For example:

```text
birth_date
age
```

Age can be calculated from the date of birth and the current date.

Derived values are often calculated when queried instead of stored. However, storing them may be justified for performance, historical snapshots, or business requirements.

# 🗁 Entity Naming Conventions

Consistent entity names make database schemas easier to understand and maintain.

Recommended practices:

* Use meaningful business terms.
* Prefer clear and descriptive names.
* Avoid ambiguous abbreviations.
* Choose a consistent singular or plural naming convention.
* Use consistent casing and separators.
* Avoid database reserved keywords.
* Keep names stable when possible.

Examples:

| Preferred name | Avoid |
| --- | --- |
| Customer | Cstmr |
| OrderItem | OI |
| ProductCategory | PC |
| PaymentTransaction | PT |
| ShippingAddress | Addr |

Both singular and plural table names are valid design choices. Choose one convention and apply it consistently.

For example, a singular naming convention:

```sql
CREATE TABLE customer (...);
CREATE TABLE product (...);
CREATE TABLE order_item (...);
```

# 🗁 Converting Entities into Database Tables

In a relational database, entity types are commonly represented as tables.

Entity instances become rows, and attributes become columns.

Consider this conceptual entity:

```text
Customer
-------------------------
customer_id
first_name
last_name
email
created_at
```

A corresponding PostgreSQL table:

```sql
CREATE TABLE customer (
    customer_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    first_name VARCHAR(100) NOT NULL,
    last_name VARCHAR(100) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

Insert an entity instance:

```sql
INSERT INTO customer (
    first_name,
    last_name,
    email
)
VALUES (
    'Muhammad',
    'Iqbal',
    'muhammad@example.com'
);
```

Retrieve entity instances:

```sql
SELECT
    customer_id,
    first_name,
    last_name,
    email,
    created_at
FROM customer;
```

The table represents the entity type, and each returned row represents an entity instance.

# 🗁 Practical Example: E-Commerce Entities

Consider a basic e-commerce system.

Its requirements include:

* Customers can create multiple orders.
* Orders contain one or more products.
* Products belong to categories.
* Each order has payment information.
* Customers can save multiple addresses.

The initial entity identification might look like this:

```text
Customer
Product
Category
Order
OrderItem
Payment
Address
```

A simplified relational representation:

```text
Customer
    customer_id (PK)
    name
    email

Category
    category_id (PK)
    name

Product
    product_id (PK)
    category_id (FK)
    name
    price

Order
    order_id (PK)
    customer_id (FK)
    order_date
    status

OrderItem
    order_id (PK, FK)
    product_id (PK, FK)
    quantity
    unit_price

Payment
    payment_id (PK)
    order_id (FK)
    amount
    payment_method
    status

Address
    address_id (PK)
    customer_id (FK)
    street
    city
    postal_code
```

This is an initial model. Additional business rules may require changes.

For example:

* If a product can belong to multiple categories, introduce a `ProductCategory` associative entity.
* If an order can have multiple payment attempts, model payments as separate records associated with the order.
* If customers can designate one address as their default, add an appropriate attribute or relationship.
* If order items must preserve the historical product description, store the relevant snapshot values on `OrderItem`.

Entity identification should reflect actual business requirements rather than assumptions about how an application might work.

# 🗁 Common Entity Modeling Mistakes

**Creating an entity for every noun**

Not every noun represents an independently managed concept. Some nouns are better modeled as attributes.

**Combining unrelated concepts**

For example, storing customer, order, and payment information in one table makes the model difficult to maintain.

**Using attributes as entities unnecessarily**

A simple property such as `customer_status` does not automatically need its own table. A separate lookup entity may be appropriate when statuses have additional properties or management requirements.

**Ignoring entity identity**

Every independently identifiable entity should have a reliable identification strategy.

**Duplicating entity definitions**

If customer information is stored independently in multiple places, updates can become inconsistent. Model shared concepts deliberately.

**Ignoring historical requirements**

A product's current price may change, but an old order should normally retain the price charged when it was placed.

# 🗁 Best Practices

* Identify entities from business requirements and workflows.
* Give each entity a clear responsibility.
* Separate independent concepts into appropriate entities.
* Define a reliable identity for every entity.
* Use attributes to describe entities, not unrelated concepts.
* Identify weak and associative entities where appropriate.
* Avoid unnecessary duplication.
* Consider historical data requirements.
* Use consistent naming conventions.
* Validate the model against real application use cases.

# 🗁 Practice Exercises

### 🖆 Exercise: Library Management System

Identify the entities for a library management system with these requirements:

* Members can borrow books.
* Each book can have multiple physical copies.
* Librarians manage borrowing records.
* Members can reserve unavailable books.
* Each borrowing record has a borrowing date and return date.

Try to identify:

* Strong entities
* Possible weak entities
* Associative entities
* Important attributes

### 🖆 Exercise: E-Commerce System

Identify entities for an e-commerce platform with these requirements:

* Customers can place orders.
* Products belong to brands.
* Products can have multiple images.
* Orders contain multiple products.
* Customers can submit product reviews.
* Customers can have multiple addresses.

Then determine which concepts should be entities and which should be attributes.

### 🖆 Exercise: Entity vs. Attribute

Classify the following concepts for a student management system:

| Concept | Possible classification |
| --- | --- |
| Student | Entity |
| Student name | Attribute |
| Department | Entity |
| Enrollment date | Attribute of Enrollment |
| Course | Entity |
| Grade | Attribute of Enrollment |
| Student phone numbers | Multivalued attribute or related entity |

Explain why each classification makes sense.

# 🗁 Knowledge Check

* What is an entity in database design?
* What is the difference between an entity type and an entity instance?
* What distinguishes a strong entity from a weak entity?
* When should an associative entity be introduced?
* What is the difference between an entity and an attribute?
* How can a multivalued attribute be represented in a relational database?
* Why should entity identification begin with business requirements?
* Why might an order item need to store a historical product price?

# 🗁 Key Takeaways

* An entity represents a distinct concept that a database needs to track.
* Entity types define categories; entity instances represent individual occurrences.
* Attributes describe entity properties.
* Strong entities have their own identification, while weak entities depend on an owner entity for identification.
* Associative entities represent relationships and can store relationship-specific attributes.
* Relational databases commonly represent entities as tables, instances as rows, and attributes as columns.
* Good entity identification provides the foundation for relationships, keys, normalization, and schema design.

# 🗁 Further Reading

* [Database Design — Microsoft Learn](https://learn.microsoft.com/en-us/office/troubleshoot/access/database-design-basics)
* [PostgreSQL Documentation](https://www.postgresql.org/docs/)
* [Entity–Relationship Model — Wikipedia](https://en.wikipedia.org/wiki/Entity%E2%80%93relationship_model)
