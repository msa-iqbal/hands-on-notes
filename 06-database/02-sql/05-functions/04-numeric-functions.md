# SQL Numeric Functions

Numeric functions are built-in SQL functions used to perform mathematical calculations and manipulate numeric values.

They are essential for applications that handle:

* Financial calculations.
* Product pricing.
* Discounts and taxes.
* Salary calculations.
* Statistical analysis.
* Scientific computations.
* Banking transactions.
* E-commerce order totals.
* Reporting and analytics.

PostgreSQL provides many numeric functions for performing arithmetic operations, rounding values, calculating powers, finding square roots, and generating random numbers.

# 🗁 Understanding Numeric Data Types

Before learning numeric functions, understand the common PostgreSQL numeric data types.

| Data Type | Description | Example |
| --- | --- | --- |
| `SMALLINT` | Small-range integer | `100` |
| `INTEGER` | Standard integer | `25000` |
| `BIGINT` | Large-range integer | `9876543210` |
| `DECIMAL` | Exact decimal number | `1250.50` |
| `NUMERIC` | Exact decimal number | `99999.99` |
| `REAL` | Single-precision floating-point | `3.14159` |
| `DOUBLE PRECISION` | Double-precision floating-point | `3.141592653589793` |
| `SERIAL` | Auto-incrementing integer convenience type | `1` |

For financial calculations, prefer NUMERIC or DECIMAL because they represent decimal values exactly within their declared precision and scale.

Example:

```sql
CREATE TABLE products (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    price NUMERIC(12, 2) NOT NULL,
    discount NUMERIC(5, 2) DEFAULT 0
);
```

# 🗁 ABS()

`ABS()` returns the absolute value of a number.

The absolute value represents the non-negative magnitude of a number.

Syntax:

```sql
ABS(number)
```

Example:

```sql
SELECT ABS(-25);
```

Result:

```text
25
```

Another example:

```sql
SELECT ABS(25);
```

Result:

```text
25
```

**Use ABS() with table data**

```sql
SELECT
    id,
    name,
    ABS(price - 1000) AS price_difference
FROM products;
```

This calculates the absolute difference between each product's price and 1000.

# 🗁 ROUND()

`ROUND()` rounds a numeric value to the nearest integer or a specified number of decimal places.

Syntax:

```sql
ROUND(number)
```

Or:

```sql
ROUND(number, decimal_places)
```

**Round to an integer**

```sql
SELECT ROUND(12.56);
```

Result:

```text
13
```

**Round to two decimal places**

```sql
SELECT ROUND(12.5678, 2);
```

Result:

```text
12.57
```

**Round to one decimal place**

```sql
SELECT ROUND(12.5678, 1);
```

Result:

```text
12.6
```

**Round to zero decimal places**

```sql
SELECT ROUND(12.5678, 0);
```

Result:

```text
13
```

**Round negative values**

```sql
SELECT ROUND(-12.56, 1);
```

Result:

```text
-12.6
```

**Use ROUND() for financial calculations**

```sql
SELECT
    name,
    price,
    ROUND(price * 0.15, 2) AS tax
FROM products;
```

This calculates 15% tax and rounds the result to two decimal places.

# 🗁 CEIL() and CEILING()

`CEIL()` returns the smallest integer greater than or equal to a numeric value.

`CEILING()` is an equivalent function name in PostgreSQL.

Syntax:

```sql
CEIL(number)
```

Example:

```sql
SELECT CEIL(12.1);
```

Result:

```text
13
```

Another example:

```sql
SELECT CEIL(12.9);
```

Result:

```text
13
```

For negative values:

```sql
SELECT CEIL(-12.1);
```

Result:

```text
-12
```

**CEILING() example**

```sql
SELECT CEILING(15.2);
```

Result:

```text
16
```

A practical example is calculating the number of delivery days when partial days must count as a full day.

```sql
SELECT CEIL(10.5);
```

Result:

```text
11
```

# 🗁 FLOOR()

`FLOOR()` returns the largest integer less than or equal to a numeric value.

Syntax:

```sql
FLOOR(number)
```

Example:

```sql
SELECT FLOOR(12.9);
```

Result:

```text
12
```

Another example:

```sql
SELECT FLOOR(12.1);
```

Result:

```text
12
```

For negative values:

```sql
SELECT FLOOR(-12.1);
```

Result:

```text
-13
```

**CEIL() vs FLOOR()**

| Function | Behavior | Example | Result |
| --- | --- | --- | --- |
| `CEIL()` | Rounds toward positive infinity | `CEIL(12.3)` | `13` |
| `FLOOR()` | Rounds toward negative infinity | `FLOOR(12.3)` | `12` |
| `ROUND()` | Rounds to nearest value | `ROUND(12.6)` | `13` |

These functions are useful for pagination calculations, billing units, and numerical analysis.

# 🗁 TRUNC()

`TRUNC()` removes decimal places without rounding.

Syntax:

```sql
TRUNC(number)
```

Or:

```sql
TRUNC(number, decimal_places)
```

Example:

```sql
SELECT TRUNC(12.9876);
```

Result:

```text
12
```

**Truncate to two decimal places**

```sql
SELECT TRUNC(12.9876, 2);
```

Result:

```text
12.98
```

**Truncate to one decimal place**

```sql
SELECT TRUNC(12.9876, 1);
```

Result:

```text
12.9
```

**Truncate to zero decimal places**

```sql
SELECT TRUNC(12.9876, 0);
```

Result:

```text
12
```

For negative values:

```sql
SELECT TRUNC(-12.9876, 2);
```

Result:

```text
-12.98
```

Unlike FLOOR(), TRUNC() removes the fractional portion toward zero.

# 🗁 MOD()

`MOD()` returns the remainder after division.

Syntax:

```sql
MOD(number, divisor)
```

Example:

```sql
SELECT MOD(10, 3);
```

Result:

```text
1
```

Another example:

```sql
SELECT MOD(20, 5);
```

Result:

```text
0
```

**Check even and odd numbers**

```sql
SELECT
    MOD(10, 2) AS even_remainder,
    MOD(11, 2) AS odd_remainder;
```

Result:

| even_remainder | odd_remainder |
|---:|---:|
| 0 | 1 |

**Find even-numbered records**

```sql
SELECT *
FROM products
WHERE MOD(id, 2) = 0;
```

**Find odd-numbered records**

```sql
SELECT *
FROM products
WHERE MOD(id, 2) = 1;
```

PostgreSQL also supports the `%` operator for remainder calculations.

```sql
SELECT 10 % 3;
```

Result:

```text
1
```

# 🗁 POWER()

`POWER()` raises a number to a specified exponent.

Syntax:

```sql
POWER(base, exponent)
```

Example:

```sql
SELECT POWER(2, 3);
```

Result:

```text
8
```

Another example:

```sql
SELECT POWER(5, 2);
```

Result:

```text
25
```

**Calculate a square**

```sql
SELECT POWER(10, 2);
```

Result:

```text
100
```

**Calculate a cube**

```sql
SELECT POWER(3, 3);
```

Result:

```text
27
```

**Calculate fractional powers**

```sql
SELECT POWER(16, 0.5);
```

Result:

```text
4
```

POWER() is useful in scientific calculations, geometry, and financial formulas.

# 🗁 SQRT()

`SQRT()` returns the square root of a number.

Syntax:

```sql
SQRT(number)
```

Example:

```sql
SELECT SQRT(25);
```

Result:

```text
5
```

Another example:

```sql
SELECT SQRT(144);
```

Result:

```text
12
```

**Calculate the square root of a decimal**

```sql
SELECT SQRT(2);
```

This returns an approximate floating-point result.

SQRT() requires a non-negative input. A negative input produces an error.

# 🗁 CBRT()

`CBRT()` returns the cube root of a number.

Syntax:

```sql
CBRT(number)
```

Example:

```sql
SELECT CBRT(27);
```

Result:

```text
3
```

Unlike SQRT(), CBRT() supports negative inputs.

```sql
SELECT CBRT(-27);
```

Result:

```text
-3
```

# 🗁 EXP()

`EXP()` returns the exponential value of a number.

It calculates Euler's number raised to the specified power.

Mathematically:

\[
EXP(x) = e^x
\]

Syntax:

```sql
EXP(number)
```

Example:

```sql
SELECT EXP(1);
```

Result:

```text
2.718281828459045...
```

Another example:

```sql
SELECT EXP(2);
```

This calculates \(e^2\).

EXP() is useful in scientific calculations, probability models, and exponential growth formulas.

# 🗁 LN() and LOG()

PostgreSQL provides logarithmic functions.

**LN()**

Returns the natural logarithm of a number.

Syntax:

```sql
LN(number)
```

Example:

```sql
SELECT LN(10);
```

This returns the natural logarithm of 10.

**LOG()**

Returns the base-10 logarithm when one argument is supplied.

```sql
SELECT LOG(100);
```

Result:

```text
2
```

PostgreSQL also supports a two-argument form:

```sql
LOG(base, number)
```

Example:

```sql
SELECT LOG(2, 8);
```

Result:

```text
3
```

This calculates:

\[
\log_2(8) = 3
\]

**LN() vs LOG()**

| Function | Meaning | Example |
| --- | --- | --- |
| `LN(10)` | Natural logarithm | \(\ln(10)\) |
| `LOG(100)` | Base-10 logarithm | \(\log_{10}(100)=2\) |
| `LOG(2, 8)` | Logarithm with a specified base | \(\log_2(8)=3\) |

# 🗁 SIGN()

`SIGN()` returns the sign of a number.

Possible results:

* `-1` for negative numbers.
* `0` for zero.
* `1` for positive numbers.

Syntax:

```sql
SIGN(number)
```

Examples:

```sql
SELECT
    SIGN(-25) AS negative_value,
    SIGN(0) AS zero_value,
    SIGN(25) AS positive_value;
```

Result:

| negative_value | zero_value | positive_value |
|---:|---:|---:|
| -1 | 0 | 1 |

This function can be useful for classifying numeric values.

# 🗁 PI()

`PI()` returns the mathematical constant π.

Example:

```sql
SELECT PI();
```

Result:

```text
3.141592653589793
```

Calculate the area of a circle:

```sql
SELECT PI() * POWER(5, 2) AS circle_area;
```

This calculates the area of a circle with a radius of five units.

# 🗁 RANDOM()

`RANDOM()` returns a pseudo-random floating-point value between 0 and 1.

The lower boundary is included, while the upper boundary is excluded.

Syntax:

```sql
RANDOM()
```

Example:

```sql
SELECT RANDOM();
```

Possible result:

```text
0.734829104
```

**Generate a random integer between 1 and 100**

```sql
SELECT FLOOR(RANDOM() * 100 + 1)::INTEGER;
```

**Generate random values for records**

```sql
SELECT
    id,
    name,
    RANDOM() AS random_value
FROM products;
```

**Select random records**

```sql
SELECT *
FROM products
ORDER BY RANDOM()
LIMIT 3;
```

This is convenient for small tables and sampling. For large tables, sorting every row randomly can be expensive.

# 🗁 GREATEST() and LEAST()

These functions return the largest and smallest values from a list of expressions.

**GREATEST()**

Returns the largest value.

```sql
SELECT GREATEST(10, 25, 15, 5);
```

Result:

```text
25
```

**LEAST()**

Returns the smallest value.

```sql
SELECT LEAST(10, 25, 15, 5);
```

Result:

```text
5
```

**Use GREATEST() and LEAST() with table data**

```sql
SELECT
    name,
    price,
    GREATEST(price, 100) AS minimum_adjusted_price,
    LEAST(price, 5000) AS maximum_adjusted_price
FROM products;
```

In PostgreSQL, NULL arguments are ignored when at least one non-NULL argument exists. If all arguments are NULL, the result is NULL.

# 🗁 DIV()

`DIV()` performs integer division and returns the quotient without the fractional portion.

Syntax:

```sql
DIV(dividend, divisor)
```

Example:

```sql
SELECT DIV(10, 3);
```

Result:

```text
3
```

Another example:

```sql
SELECT DIV(20, 5);
```

Result:

```text
4
```

PostgreSQL also supports the `/` operator.

For integer operands, integer division truncates the fractional portion.

```sql
SELECT 10 / 3;
```

Result:

```text
3
```

For decimal division:

```sql
SELECT 10.0 / 3;
```

This returns a fractional result.

# 🗁 Numeric Functions with Table Data

Create a sample products table:

```sql
CREATE TABLE numeric_products (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    price NUMERIC(12, 2) NOT NULL,
    quantity INTEGER NOT NULL,
    discount NUMERIC(5, 2) DEFAULT 0
);
```

Insert sample records:

```sql
INSERT INTO numeric_products
    (name, price, quantity, discount)
VALUES
    ('Laptop', 85000.75, 5, 10),
    ('Keyboard', 2500.50, 20, 5),
    ('Mouse', 850.25, 30, 0),
    ('Monitor', 22000.90, 8, 15),
    ('Headphones', 4500.99, 12, 7.5);
```

**Calculate discounted prices**

```sql
SELECT
    name,
    price,
    discount,
    ROUND(
        price - (price * discount / 100),
        2
    ) AS discounted_price
FROM numeric_products;
```

**Calculate total inventory value**

```sql
SELECT
    name,
    price,
    quantity,
    ROUND(price * quantity, 2) AS inventory_value
FROM numeric_products;
```

**Calculate total inventory value**

```sql
SELECT
    ROUND(SUM(price * quantity), 2) AS total_inventory_value
FROM numeric_products;
```

**Calculate average product price**

```sql
SELECT
    ROUND(AVG(price), 2) AS average_price
FROM numeric_products;
```

**Find the cheapest and most expensive products**

```sql
SELECT
    MIN(price) AS cheapest_price,
    MAX(price) AS highest_price
FROM numeric_products;
```

# 🗁 Numeric Operators vs Numeric Functions

PostgreSQL supports both mathematical operators and numeric functions.

| Operation | Operator | Function |
| --- | --- | --- |
| Addition | `+` | — |
| Subtraction | `-` | — |
| Multiplication | `*` | — |
| Division | `/` | `DIV()` for integer quotient |
| Remainder | `%` | `MOD()` |
| Absolute value | — | `ABS()` |
| Power | — | `POWER()` |
| Square root | — | `SQRT()` |
| Rounding | — | `ROUND()` |
| Ceiling | — | `CEIL()` |
| Floor | — | `FLOOR()` |

Example:

```sql
SELECT
    10 + 5 AS addition,
    10 - 5 AS subtraction,
    10 * 5 AS multiplication,
    10 / 5 AS division,
    10 % 3 AS remainder;
```

# 🗁 Numeric Precision and Financial Calculations

Numeric precision is important when working with money.

Consider:

```sql
SELECT 0.1 + 0.2;
```

Floating-point arithmetic may produce an approximation rather than an exact decimal result.

For financial values, use NUMERIC:

```sql
SELECT
    0.10::NUMERIC + 0.20::NUMERIC;
```

Result:

```text
0.30
```

Define precision and scale explicitly when appropriate:

```sql
CREATE TABLE invoices (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    subtotal NUMERIC(12, 2) NOT NULL,
    tax NUMERIC(12, 2) NOT NULL,
    total NUMERIC(12, 2) NOT NULL
);
```

Here:

* Precision is the maximum number of significant decimal digits.
* Scale is the number of digits after the decimal point.
* `NUMERIC(12, 2)` allows up to 12 total digits, including 2 fractional digits.

Avoid relying on floating-point types for exact financial calculations.

# 🗁 Common Mistakes

**Confusing ROUND() and TRUNC()**

ROUND() rounds to the nearest value, while TRUNC() removes fractional digits without rounding.

**Confusing CEIL() and FLOOR()**

CEIL() moves toward positive infinity, while FLOOR() moves toward negative infinity.

**Ignoring numeric precision**

Floating-point values are approximate. Use NUMERIC for exact decimal calculations.

**Dividing integers unintentionally**

Integer division removes the fractional portion.

Use a decimal operand when fractional results are required.

```sql
SELECT 10::NUMERIC / 3;
```

**Using MOD() with a zero divisor**

Division or remainder operations with zero as the divisor produce an error.

**Using RANDOM() for security-sensitive values**

RANDOM() is not a cryptographically secure random generator. Do not use it for passwords, authentication tokens, or security secrets.

**Assuming numeric functions prevent overflow**

Large calculations can exceed the supported range or precision of a data type.

Choose suitable numeric types for the expected values.

**Ignoring rounding rules in financial systems**

Rounding at intermediate stages can produce different results from rounding only the final total. Define a consistent rounding policy for financial calculations.

# 🗁 Practical Exercises

Create a table:

```sql
CREATE TABLE sales (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    product_name VARCHAR(100) NOT NULL,
    price NUMERIC(12, 2) NOT NULL,
    quantity INTEGER NOT NULL,
    discount NUMERIC(5, 2) DEFAULT 0
);
```

Insert sample records:

```sql
INSERT INTO sales
    (product_name, price, quantity, discount)
VALUES
    ('Laptop', 85000.75, 5, 10),
    ('Keyboard', 2500.50, 20, 5),
    ('Mouse', 850.25, 30, 0),
    ('Monitor', 22000.90, 8, 15),
    ('Headphones', 4500.99, 12, 7.5);
```

**Exercise: Basic Numeric Functions**

* Find the absolute value of a negative number.
* Round a decimal to two places.
* Round a decimal to the nearest integer.
* Truncate a decimal to two places.
* Find the ceiling of a decimal.
* Find the floor of a decimal.

**Exercise: Mathematical Functions**

* Calculate the square of a number.
* Calculate the cube of a number.
* Calculate the square root of a number.
* Calculate the cube root of a negative number.
* Calculate an exponential value.
* Calculate a natural logarithm.
* Calculate a base-10 logarithm.

**Exercise: Numeric Operations**

* Find the remainder after division.
* Identify even and odd numbers.
* Perform integer division.
* Perform decimal division.
* Compare GREATEST() and LEAST().

**Exercise: Product Calculations**

* Calculate the discounted price of every product.
* Calculate the total price for each product's inventory.
* Calculate the total inventory value.
* Calculate the average product price.
* Find the cheapest product.
* Find the most expensive product.
* Calculate 15% tax for every product.
* Calculate the final price after discount and tax.

**Exercise: Random Values**

* Generate a random decimal.
* Generate a random integer between 1 and 100.
* Retrieve three random products.
* Compare RANDOM() values across multiple queries.

**Exercise: Precision**

* Compare REAL and NUMERIC calculations.
* Calculate 0.1 + 0.2 using NUMERIC.
* Calculate 0.1 + 0.2 using floating-point values.
* Round a financial calculation to two decimal places.
* Observe how integer division differs from decimal division.

# 🗁 Knowledge Check

* What are numeric functions?
* What is the purpose of ABS()?
* What is the difference between ROUND() and TRUNC()?
* What does CEIL() return?
* What does FLOOR() return?
* What is the difference between CEIL() and FLOOR() for negative values?
* What does MOD() calculate?
* What is the difference between MOD() and the `%` operator?
* What does POWER() calculate?
* What does SQRT() return?
* What is the purpose of CBRT()?
* What is the difference between LN() and LOG()?
* What does SIGN() return?
* What does RANDOM() generate?
* What is the difference between GREATEST() and LEAST()?
* What does DIV() return?
* What is the difference between integer and decimal division?
* Why is NUMERIC preferred for financial calculations?
* What are precision and scale?
* Why should rounding policies be consistent in financial systems?

# 🗁 Key Takeaways

* Numeric functions perform mathematical calculations on numeric values.
* ABS() returns the absolute value.
* ROUND() rounds values to a specified precision.
* TRUNC() removes fractional digits without rounding.
* CEIL() and FLOOR() round toward positive and negative infinity, respectively.
* MOD() calculates the remainder after division.
* POWER() calculates exponential powers.
* SQRT() and CBRT() calculate square and cube roots.
* EXP(), LN(), and LOG() perform exponential and logarithmic calculations.
* SIGN() identifies whether a number is negative, zero, or positive.
* RANDOM() generates pseudo-random values.
* GREATEST() and LEAST() return the maximum and minimum values.
* DIV() performs integer quotient division.
* NUMERIC provides exact decimal arithmetic suitable for financial calculations.
* Precision and scale should be selected according to application requirements.

# 🗁 Further Reading

* [PostgreSQL Documentation — Mathematical Functions and Operators](https://www.postgresql.org/docs/current/functions-math.html)
* [PostgreSQL Documentation — Numeric Types](https://www.postgresql.org/docs/current/datatype-numeric.html)
* [PostgreSQL Documentation — Aggregate Functions](https://www.postgresql.org/docs/current/functions-aggregate.html)
