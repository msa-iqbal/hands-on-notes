# HTML Tables

HTML tables organize and display structured data in rows and columns. They are useful for presenting information such as employee records, product comparisons, financial reports, schedules, and other datasets where relationships between values matter.

Tables should be used for **tabular data**, not for general page layout. CSS Grid and Flexbox are more appropriate for arranging page components.

# 🗁 Basic Table Structure

The `<table>` element defines a table. Rows are created with `<tr>`, header cells with `<th>`, and data cells with `<td>`.

```html
<table>
  <tr>
    <th>Name</th>
    <th>Role</th>
    <th>Department</th>
  </tr>
  <tr>
    <td>Rahim</td>
    <td>Developer</td>
    <td>Engineering</td>
  </tr>
  <tr>
    <td>Karim</td>
    <td>Designer</td>
    <td>Design</td>
  </tr>
</table>
```

The browser arranges the cells into columns based on their position in each row.

# 🗁 Table Elements

| Element | Purpose |
|---|---|
| `<table>` | Defines the table |
| `<caption>` | Provides a title or description for the table |
| `<thead>` | Groups header rows |
| `<tbody>` | Groups the main data rows |
| `<tfoot>` | Groups footer or summary rows |
| `<tr>` | Defines a table row |
| `<th>` | Defines a header cell |
| `<td>` | Defines a data cell |
| `<colgroup>` | Groups columns for shared styling |
| `<col>` | Defines properties for one or more columns |

# 🗁 Table Sections

HTML provides semantic elements for dividing a table into meaningful sections.

* `<thead>` contains column or row headings.
* `<tbody>` contains the primary table data.
* `<tfoot>` contains summary information, totals, or other footer data.

```html
<table>
  <thead>
    <tr>
      <th>Product</th>
      <th>Quantity</th>
      <th>Price</th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>Keyboard</td>
      <td>5</td>
      <td>$25</td>
    </tr>
    <tr>
      <td>Mouse</td>
      <td>10</td>
      <td>$15</td>
    </tr>
  </tbody>

  <tfoot>
    <tr>
      <th colspan="2">Total</th>
      <td>$275</td>
    </tr>
  </tfoot>
</table>
```

These sections improve document structure and make tables easier to style and understand.

# 🗁 Table Captions

The `<caption>` element provides a title or description for a table.

```html
<table>
  <caption>Monthly Employee Attendance</caption>

  <thead>
    <tr>
      <th>Employee</th>
      <th>Present Days</th>
      <th>Absent Days</th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>Rahim</td>
      <td>25</td>
      <td>1</td>
    </tr>
    <tr>
      <td>Karim</td>
      <td>23</td>
      <td>3</td>
    </tr>
  </tbody>
</table>
```

A caption is especially helpful for screen reader users because it identifies the table's subject before they navigate its cells.

By default, browsers display captions above tables. CSS can change their position using `caption-side`.

```css
caption {
  caption-side: bottom;
  padding: 10px;
  font-style: italic;
}
```

# 🗁 Header Cells

The `<th>` element defines a header cell. Header cells describe the data in a row or column.

```html
<table>
  <thead>
    <tr>
      <th scope="col">Employee ID</th>
      <th scope="col">Name</th>
      <th scope="col">Position</th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <th scope="row">EMP-101</th>
      <td>Rahim</td>
      <td>Developer</td>
    </tr>
    <tr>
      <th scope="row">EMP-102</th>
      <td>Karim</td>
      <td>Designer</td>
    </tr>
  </tbody>
</table>
```

The `scope` attribute identifies the cells associated with a header:

| Value | Meaning |
|---|---|
| `col` | Header applies to the cells in its column |
| `row` | Header applies to the cells in its row |
| `colgroup` | Header applies to a group of columns |
| `rowgroup` | Header applies to a group of rows |

Use `scope="col"` for column headings and `scope="row"` for row headings when appropriate.

# 🗁 Table Data Cells

The `<td>` element represents an ordinary data cell.

```html
<table>
  <tr>
    <th>Technology</th>
    <th>Category</th>
    <th>Usage</th>
  </tr>
  <tr>
    <td>HTML</td>
    <td>Markup</td>
    <td>Web structure</td>
  </tr>
  <tr>
    <td>CSS</td>
    <td>Stylesheet</td>
    <td>Web presentation</td>
  </tr>
</table>
```

A data cell can contain other HTML elements, including links, images, buttons, and text formatting elements.

```html
<table>
  <tr>
    <th>Product</th>
    <th>Details</th>
  </tr>
  <tr>
    <td>Keyboard</td>
    <td>
      <strong>Mechanical Keyboard</strong>
      <p>RGB lighting and USB connectivity.</p>
      <a href="/products/keyboard">View product</a>
    </td>
  </tr>
</table>
```

# 🗁 Merging Cells

HTML supports merging cells horizontally and vertically through `colspan` and `rowspan`.

# 🗁 Colspan

The `colspan` attribute makes a cell span multiple columns.

```html
<table>
  <tr>
    <th>Name</th>
    <th colspan="2">Contact Information</th>
  </tr>
  <tr>
    <td>Rahim</td>
    <td>rahim@example.com</td>
    <td>01700000000</td>
  </tr>
</table>
```

The header `Contact Information` occupies two columns.

# 🗁 Rowspan

The `rowspan` attribute makes a cell span multiple rows.

```html
<table>
  <tr>
    <th>Department</th>
    <th>Employee</th>
  </tr>
  <tr>
    <td rowspan="2">Engineering</td>
    <td>Rahim</td>
  </tr>
  <tr>
    <td>Karim</td>
  </tr>
</table>
```

The `Engineering` cell occupies two rows.

# 🗁 Combining Colspan and Rowspan

Both attributes can be used in the same table.

```html
<table>
  <tr>
    <th rowspan="2">Department</th>
    <th colspan="2">Employees</th>
  </tr>
  <tr>
    <th>Male</th>
    <th>Female</th>
  </tr>
  <tr>
    <td>Engineering</td>
    <td>12</td>
    <td>8</td>
  </tr>
</table>
```

When merging cells, ensure the remaining cells in each row form a consistent table structure. A cell spanning multiple columns or rows occupies those positions, so additional cells must not duplicate them.

# 🗁 Column Groups

The `<colgroup>` and `<col>` elements allow styling columns without adding classes to every cell.

```html
<table>
  <colgroup>
    <col class="name-column">
    <col class="role-column">
    <col class="salary-column">
  </colgroup>

  <thead>
    <tr>
      <th>Name</th>
      <th>Role</th>
      <th>Salary</th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>Rahim</td>
      <td>Developer</td>
      <td>$2,000</td>
    </tr>
  </tbody>
</table>
```

```css
.name-column {
  background-color: #f0f0f0;
}

.salary-column {
  background-color: #e8f5e9;
}
```

The `span` attribute can make a `<col>` represent multiple consecutive columns.

```html
<table>
  <colgroup>
    <col span="2" class="text-columns">
    <col class="numeric-column">
  </colgroup>

  <tr>
    <th>Product</th>
    <th>Category</th>
    <th>Price</th>
  </tr>
  <tr>
    <td>Keyboard</td>
    <td>Accessories</td>
    <td>$25</td>
  </tr>
</table>
```

Column styling has limitations. Properties such as background, border, width, and visibility can apply to columns, but most ordinary text and box styling properties must be applied to individual cells.

# 🗁 Basic Table Styling

CSS controls table appearance, spacing, borders, alignment, and typography.

```html
<table class="employee-table">
  <thead>
    <tr>
      <th>ID</th>
      <th>Name</th>
      <th>Position</th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>101</td>
      <td>Rahim</td>
      <td>Developer</td>
    </tr>
    <tr>
      <td>102</td>
      <td>Karim</td>
      <td>Designer</td>
    </tr>
  </tbody>
</table>
```

```css
.employee-table {
  width: 100%;
  border-collapse: collapse;
  font-family: Arial, sans-serif;
}

.employee-table th,
.employee-table td {
  border: 1px solid #ccc;
  padding: 12px;
  text-align: left;
}

.employee-table th {
  background-color: #f2f2f2;
}
```

# 🗁 Border Collapse

The `border-collapse` property determines whether adjacent cell borders are combined or separated.

```css
table {
  border-collapse: collapse;
}
```

Possible values:

| Value | Description |
|---|---|
| `collapse` | Adjacent borders combine into a single border |
| `separate` | Each cell maintains its own border |

For separate borders, `border-spacing` controls the distance between cells.

```css
table {
  border-collapse: separate;
  border-spacing: 8px;
}
```

`border-spacing` has no effect when `border-collapse: collapse` is active.

# 🗁 Cell Padding and Alignment

Use CSS padding to control the space inside cells.

```css
th,
td {
  padding: 12px 16px;
}
```

Use `text-align` for horizontal text alignment.

```css
.numeric-cell {
  text-align: right;
}

.centered-cell {
  text-align: center;
}
```

Use `vertical-align` to control vertical alignment within cells.

```css
td {
  vertical-align: middle;
}
```

Common `vertical-align` values include:

* `top`
* `middle`
* `bottom`
* `baseline`

# 🗁 Alternating Row Colors

The `:nth-child()` pseudo-class can style alternating rows.

```css
tbody tr:nth-child(even) {
  background-color: #f5f5f5;
}

tbody tr:nth-child(odd) {
  background-color: #ffffff;
}
```

This pattern is commonly called zebra striping. It improves readability when tables contain many rows.

# 🗁 Hover Effects

The `:hover` pseudo-class can highlight a row when the pointer moves over it.

```css
tbody tr:hover {
  background-color: #eaf2ff;
}
```

For accessibility, do not rely only on hover to communicate important information. Touchscreen users and keyboard users may not have the same pointer interaction.

# 🗁 Table Width and Layout

The `width` property controls the table's available width.

```css
table {
  width: 100%;
}
```

The `table-layout` property controls how the browser calculates column widths.

```css
table {
  width: 100%;
  table-layout: fixed;
}
```

Common values:

| Value | Description |
|---|---|
| `auto` | Browser calculates column widths based on content |
| `fixed` | Column layout is determined primarily by table width and column sizing |

With `table-layout: fixed`, the browser can render large tables more predictably because it does not need to inspect all cell content to determine column widths.

Use `overflow-wrap` to help long text fit within cells.

```css
td {
  overflow-wrap: anywhere;
}
```

# 🗁 Responsive Tables

Tables with many columns can exceed the available width on mobile devices. A common solution is to place the table inside a horizontally scrollable wrapper.

```html
<div class="table-wrapper">
  <table>
    <thead>
      <tr>
        <th>ID</th>
        <th>Name</th>
        <th>Department</th>
        <th>Email</th>
        <th>Phone</th>
        <th>Location</th>
      </tr>
    </thead>

    <tbody>
      <tr>
        <td>101</td>
        <td>Rahim</td>
        <td>Engineering</td>
        <td>rahim@example.com</td>
        <td>01700000000</td>
        <td>Dhaka</td>
      </tr>
    </tbody>
  </table>
</div>
```

```css
.table-wrapper {
  width: 100%;
  overflow-x: auto;
}

.table-wrapper table {
  width: 100%;
  min-width: 700px;
  border-collapse: collapse;
}

.table-wrapper th,
.table-wrapper td {
  padding: 12px;
  border: 1px solid #ddd;
}
```

This approach preserves the table's column relationships while allowing horizontal scrolling when necessary.

For simpler datasets, consider reorganizing information into cards on small screens. However, ensure the relationship between headers and data remains understandable.

# 🗁 Accessible Tables

Accessibility is essential when presenting tabular data. Screen reader users need to understand which headers describe each cell.

Important practices:

* Use `<th>` for header cells and `<td>` for data cells.
* Add a meaningful `<caption>` to identify the table.
* Use `scope="col"` and `scope="row"` for straightforward header relationships.
* Keep the table structure logical.
* Avoid using tables for page layout.
* Ensure sufficient text and background contrast.
* Do not communicate status through color alone.
* Provide an accessible name and description when the table requires additional explanation.

For example:

```html
<table>
  <caption>Quarterly Sales Report</caption>

  <thead>
    <tr>
      <th scope="col">Quarter</th>
      <th scope="col">Revenue</th>
      <th scope="col">Expenses</th>
      <th scope="col">Profit</th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <th scope="row">Q1</th>
      <td>$15,000</td>
      <td>$8,000</td>
      <td>$7,000</td>
    </tr>
    <tr>
      <th scope="row">Q2</th>
      <td>$18,000</td>
      <td>$9,000</td>
      <td>$9,000</td>
    </tr>
  </tbody>
</table>
```

# 🗁 Complex Table Headers

Some tables have multiple levels of headers. In these cases, `scope="colgroup"` and `scope="rowgroup"` can help communicate relationships.

```html
<table>
  <caption>Annual Sales by Region</caption>

  <thead>
    <tr>
      <th rowspan="2" scope="col">Region</th>
      <th colspan="2" scope="colgroup">2025</th>
      <th colspan="2" scope="colgroup">2026</th>
    </tr>
    <tr>
      <th scope="col">Revenue</th>
      <th scope="col">Profit</th>
      <th scope="col">Revenue</th>
      <th scope="col">Profit</th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <th scope="row">Asia</th>
      <td>$50,000</td>
      <td>$12,000</td>
      <td>$65,000</td>
      <td>$16,000</td>
    </tr>
    <tr>
      <th scope="row">Europe</th>
      <td>$40,000</td>
      <td>$10,000</td>
      <td>$48,000</td>
      <td>$13,000</td>
    </tr>
  </tbody>
</table>
```

For especially complex tables, use the `id` attribute on header cells and the `headers` attribute on data cells to establish explicit associations.

```html
<table>
  <caption>Departmental Budget</caption>

  <thead>
    <tr>
      <th id="department">Department</th>
      <th id="allocated">Allocated Budget</th>
      <th id="spent">Actual Spending</th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <th id="engineering" scope="row">Engineering</th>
      <td headers="engineering allocated">$20,000</td>
      <td headers="engineering spent">$15,000</td>
    </tr>
  </tbody>
</table>
```

The `headers` attribute references the `id` values of the applicable header cells. This is useful when simple row and column relationships are insufficient.

# 🗁 Complete Practical Example

The following example combines semantic table structure, accessible headers, cell alignment, responsive behavior, and basic styling.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <title>Employee Directory</title>

  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 24px;
      color: #222;
    }

    h1 {
      margin-bottom: 20px;
    }

    .table-wrapper {
      width: 100%;
      overflow-x: auto;
    }

    table {
      width: 100%;
      min-width: 600px;
      border-collapse: collapse;
      table-layout: auto;
    }

    caption {
      padding: 12px;
      font-size: 1.1rem;
      font-weight: bold;
      text-align: left;
    }

    th,
    td {
      padding: 12px;
      border: 1px solid #ddd;
      text-align: left;
    }

    thead {
      background-color: #e8eef7;
    }

    tbody tr:nth-child(even) {
      background-color: #f7f7f7;
    }

    tbody tr:hover {
      background-color: #eaf2ff;
    }

    .salary {
      text-align: right;
    }
  </style>
</head>

<body>
  <h1>Employee Directory</h1>

  <div class="table-wrapper">
    <table>
      <caption>Employee Information</caption>

      <thead>
        <tr>
          <th scope="col">Employee ID</th>
          <th scope="col">Name</th>
          <th scope="col">Department</th>
          <th scope="col">Position</th>
          <th scope="col">Salary</th>
        </tr>
      </thead>

      <tbody>
        <tr>
          <th scope="row">EMP-101</th>
          <td>Rahim</td>
          <td>Engineering</td>
          <td>Developer</td>
          <td class="salary">$2,000</td>
        </tr>

        <tr>
          <th scope="row">EMP-102</th>
          <td>Karim</td>
          <td>Design</td>
          <td>UI Designer</td>
          <td class="salary">$1,800</td>
        </tr>

        <tr>
          <th scope="row">EMP-103</th>
          <td>Hasan</td>
          <td>IT Support</td>
          <td>System Administrator</td>
          <td class="salary">$1,700</td>
        </tr>
      </tbody>

      <tfoot>
        <tr>
          <th colspan="4" scope="row">Total Employees</th>
          <td>3</td>
        </tr>
      </tfoot>
    </table>
  </div>
</body>
</html>
```

# 🗁 Common Table Mistakes

* Using tables to create the overall page layout instead of CSS Grid or Flexbox.
* Using `<td>` for every cell, including column and row headings.
* Omitting meaningful captions when a table needs a title.
* Using `colspan` or `rowspan` incorrectly and creating inconsistent rows.
* Forgetting responsive handling for wide tables.
* Using excessive nested tables when a simpler structure would work.
* Using color alone to indicate important information.
* Adding unnecessary empty rows or cells for spacing.
* Using deprecated presentation attributes instead of CSS.

# 🗁 Best Practices

* Use tables only for genuinely tabular data.
* Prefer semantic elements such as `<thead>`, `<tbody>`, and `<tfoot>`.
* Provide meaningful captions for tables that need identification.
* Use `<th>` and appropriate `scope` values for header relationships.
* Use `colspan` and `rowspan` only when the data structure requires them.
* Use CSS for borders, spacing, alignment, and visual design.
* Wrap wide tables in a horizontally scrollable container.
* Keep headers descriptive and concise.
* Maintain sufficient contrast and readable text sizes.
* Test complex tables with keyboard navigation and screen readers.
* Keep data and its corresponding headers logically associated.

# 🗁 Quick Reference

| Requirement | HTML or CSS |
|---|---|
| Create a table | `<table>` |
| Create a row | `<tr>` |
| Create a header cell | `<th>` |
| Create a data cell | `<td>` |
| Add a caption | `<caption>` |
| Group header rows | `<thead>` |
| Group data rows | `<tbody>` |
| Group footer rows | `<tfoot>` |
| Merge columns | `colspan` |
| Merge rows | `rowspan` |
| Identify a column header | `scope="col"` |
| Identify a row header | `scope="row"` |
| Group columns | `<colgroup>` |
| Define column properties | `<col>` |
| Combine borders | `border-collapse: collapse` |
| Separate borders | `border-collapse: separate` |
| Set cell spacing | `border-spacing` |
| Set cell padding | `padding` |
| Align cell content | `text-align` |
| Set vertical alignment | `vertical-align` |
| Make a table responsive | `overflow-x: auto` on a wrapper |
| Alternate row colors | `tr:nth-child(even)` |

# 🗁 Official Documentation

* [MDN: HTML Table Basics](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/HTML_table_basics)
* [MDN: `<table>` Element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/table)
* [MDN: `<caption>` Element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/caption)
* [MDN: `<thead>` Element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/thead)
* [MDN: `<tbody>` Element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/tbody)
* [MDN: `<tfoot>` Element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/tfoot)
* [MDN: `<th>` Element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/th)
* [MDN: `<td>` Element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/td)
* [MDN: `<colgroup>` Element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/colgroup)
* [W3C WAI: Tables Tutorial](https://www.w3.org/WAI/tutorials/tables/)
