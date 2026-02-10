# Responsive Table

## Challenge

Create a **responsive data table** that works on all screen sizes. Demonstrate multiple approaches: horizontal scroll, stacked card layout on mobile, and a fixed header with scrollable body. Include proper accessibility with `<caption>`, `<thead>`, `<tbody>`, and `scope` attributes.

---

## Requirements

- Semantic `<table>` structure
- Accessible: `<caption>`, `scope="col"`, `scope="row"`
- Striped rows and hover effect
- Approach 1: Horizontal scroll (simplest)
- Approach 2: Stacked/card layout on mobile (`data-label`)
- Approach 3: Fixed header with scrollable body

---

## Shared HTML Structure

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Responsive Table</title>
    <link rel="stylesheet" href="table.css" />
  </head>
  <body>
    <main class="container">
      <h1>Employee Directory</h1>

      <div class="table-container">
        <table class="table" role="table">
          <caption class="table__caption">
            Company employee listing — updated January 2025
          </caption>
          <thead>
            <tr>
              <th scope="col">Name</th>
              <th scope="col">Position</th>
              <th scope="col">Department</th>
              <th scope="col">Location</th>
              <th scope="col">Salary</th>
              <th scope="col">Start Date</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td data-label="Name">Alice Johnson</td>
              <td data-label="Position">Senior Engineer</td>
              <td data-label="Department">Engineering</td>
              <td data-label="Location">New York</td>
              <td data-label="Salary">$145,000</td>
              <td data-label="Start Date">2021-03-15</td>
            </tr>
            <tr>
              <td data-label="Name">Bob Williams</td>
              <td data-label="Position">Product Manager</td>
              <td data-label="Department">Product</td>
              <td data-label="Location">San Francisco</td>
              <td data-label="Salary">$155,000</td>
              <td data-label="Start Date">2020-07-22</td>
            </tr>
            <tr>
              <td data-label="Name">Carol Martinez</td>
              <td data-label="Position">UX Designer</td>
              <td data-label="Department">Design</td>
              <td data-label="Location">Austin</td>
              <td data-label="Salary">$125,000</td>
              <td data-label="Start Date">2022-01-10</td>
            </tr>
            <tr>
              <td data-label="Name">David Chen</td>
              <td data-label="Position">DevOps Lead</td>
              <td data-label="Department">Infrastructure</td>
              <td data-label="Location">Seattle</td>
              <td data-label="Salary">$160,000</td>
              <td data-label="Start Date">2019-11-05</td>
            </tr>
            <tr>
              <td data-label="Name">Eva Thompson</td>
              <td data-label="Position">Data Analyst</td>
              <td data-label="Department">Analytics</td>
              <td data-label="Location">Chicago</td>
              <td data-label="Salary">$110,000</td>
              <td data-label="Start Date">2023-05-20</td>
            </tr>
            <tr>
              <td data-label="Name">Frank Anderson</td>
              <td data-label="Position">QA Engineer</td>
              <td data-label="Department">Engineering</td>
              <td data-label="Location">Denver</td>
              <td data-label="Salary">$105,000</td>
              <td data-label="Start Date">2022-09-01</td>
            </tr>
          </tbody>
        </table>
      </div>
    </main>
  </body>
</html>
```

---

## Base Styles (Shared)

```css
/* ========== Reset & Base ========== */
*,
*::before,
*::after {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

:root {
  --table-border: #e0e0e0;
  --table-stripe: #f8f8ff;
  --table-hover: #eef0ff;
  --table-header-bg: #1a1a2e;
  --table-header-text: #fff;
  --accent: #6c63ff;
}

body {
  font-family:
    system-ui,
    -apple-system,
    sans-serif;
  line-height: 1.6;
  background: #fafafa;
  padding: 2rem;
}

.container {
  max-width: 1000px;
  margin: 0 auto;
}

h1 {
  margin-bottom: 1.5rem;
  color: #222;
}

/* ========== Table Base ========== */
.table {
  width: 100%;
  border-collapse: collapse;
  font-size: 0.95rem;
}

.table__caption {
  caption-side: top;
  text-align: left;
  font-size: 0.85rem;
  color: #777;
  margin-bottom: 0.75rem;
  font-style: italic;
}

/* Header */
.table thead th {
  background: var(--table-header-bg);
  color: var(--table-header-text);
  font-weight: 600;
  padding: 0.85rem 1rem;
  text-align: left;
  white-space: nowrap;
}

/* Body cells */
.table tbody td {
  padding: 0.75rem 1rem;
  border-bottom: 1px solid var(--table-border);
  color: #444;
}

/* Striped rows */
.table tbody tr:nth-child(even) {
  background: var(--table-stripe);
}

/* Hover */
.table tbody tr:hover {
  background: var(--table-hover);
}

/* Focus for keyboard navigation */
.table tbody tr:focus-within {
  outline: 2px solid var(--accent);
  outline-offset: -2px;
}
```

---

## Approach 1 — Horizontal Scroll (Simplest)

> [!tip] Easiest Responsive Table
> Wrap the table in a container with `overflow-x: auto`. The table keeps its structure, and users scroll horizontally on small screens.

```css
/* Horizontal scroll wrapper */
.table-container {
  overflow-x: auto;
  -webkit-overflow-scrolling: touch; /* smooth scroll on iOS */
  border: 1px solid var(--table-border);
  border-radius: 8px;
}

/* Scroll shadow indicators */
.table-container {
  background:
    linear-gradient(to right, #fff 30%, transparent),
    linear-gradient(to left, #fff 30%, transparent),
    linear-gradient(to right, rgba(0, 0, 0, 0.08), transparent 15px),
    linear-gradient(to left, rgba(0, 0, 0, 0.08), transparent 15px);
  background-position: left, right, left, right;
  background-size:
    40px 100%,
    40px 100%,
    15px 100%,
    15px 100%;
  background-repeat: no-repeat;
  background-attachment: local, local, scroll, scroll;
}

/* Ensure table doesn't squish */
.table {
  min-width: 700px;
}
```

---

## Approach 2 — Stacked Card Layout (Mobile)

> [!tip] Best User Experience on Mobile
> Each row becomes a "card" on small screens. Column headers are shown via `data-label` and `::before`.

```css
@media (max-width: 768px) {
  .table thead {
    /* Visually hide the header row */
    position: absolute;
    width: 1px;
    height: 1px;
    padding: 0;
    margin: -1px;
    overflow: hidden;
    clip: rect(0, 0, 0, 0);
    border: 0;
  }

  .table tbody tr {
    display: block;
    margin-bottom: 1rem;
    border: 1px solid var(--table-border);
    border-radius: 8px;
    overflow: hidden;
    box-shadow: 0 1px 4px rgba(0, 0, 0, 0.05);
  }

  .table tbody tr:nth-child(even) {
    background: #fff;
  }

  .table tbody td {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 0.6rem 1rem;
    border-bottom: 1px solid #f0f0f0;
    text-align: right;
  }

  .table tbody td:last-child {
    border-bottom: none;
  }

  /* Show label from data-label attribute */
  .table tbody td::before {
    content: attr(data-label);
    font-weight: 600;
    color: #333;
    text-align: left;
    margin-right: 1rem;
    flex-shrink: 0;
  }

  /* Highlight first cell as card title */
  .table tbody td:first-child {
    background: var(--table-header-bg);
    color: var(--table-header-text);
    font-weight: 600;
  }

  .table tbody td:first-child::before {
    color: var(--table-header-text);
    opacity: 0.7;
  }
}
```

> [!warning] `data-label` Must Match Column Headers
> You must manually add `data-label="Column Name"` to every `<td>`. This creates a maintenance burden — keep labels in sync with `<th>` content.

---

## Approach 3 — Fixed Header with Scrollable Body

```css
.table-fixed-container {
  max-height: 400px;
  overflow: hidden;
  border: 1px solid var(--table-border);
  border-radius: 8px;
}

.table-fixed {
  display: block;
  width: 100%;
}

.table-fixed thead {
  display: table;
  width: 100%;
  table-layout: fixed;
  position: sticky;
  top: 0;
  z-index: 10;
}

.table-fixed tbody {
  display: block;
  max-height: 340px;
  overflow-y: auto;
}

.table-fixed tbody tr {
  display: table;
  width: 100%;
  table-layout: fixed;
}

/* OR: Simpler approach with sticky */
.simple-scroll-container {
  max-height: 400px;
  overflow-y: auto;
  border: 1px solid var(--table-border);
  border-radius: 8px;
}

.simple-scroll-container thead th {
  position: sticky;
  top: 0;
  z-index: 10;
  /* Add shadow to indicate scroll */
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}
```

> [!tip] Simplest Fixed Header
> The `position: sticky` on `<th>` approach is by far the easiest. Just wrap the table in a scrollable container and make the `<th>` sticky.

```css
/* Recommended simple approach */
.table-scroll-wrapper {
  max-height: 400px;
  overflow-y: auto;
  border-radius: 8px;
  border: 1px solid var(--table-border);
}

.table-scroll-wrapper thead th {
  position: sticky;
  top: 0;
  z-index: 1;
}
```

---

## Accessibility Requirements

| Element                | Attribute      | Purpose                                       |
| ---------------------- | -------------- | --------------------------------------------- |
| `<table>`              | `role="table"` | Explicit table semantics (optional, implicit) |
| `<caption>`            | —              | Provides a title/description for the table    |
| `<th>` in header       | `scope="col"`  | Associates header with its column             |
| `<th>` in first column | `scope="row"`  | Associates header with its row                |
| `<thead>`              | —              | Groups header rows semantically               |
| `<tbody>`              | —              | Groups body rows semantically                 |

> [!warning] Screen Reader Considerations
> When using the stacked card layout (Approach 2), the visual restructuring doesn't change the table semantics in the DOM. Screen readers still navigate it as a table, which can be confusing. For complex mobile tables, consider using `role="list"` with JS to create a true card layout.

---

## Comparison of Approaches

| Feature             | Horizontal Scroll  |    Stacked Cards     |    Fixed Header     |
| ------------------- | :----------------: | :------------------: | :-----------------: |
| **Complexity**      |        Low         |        Medium        |     Low-Medium      |
| **Mobile UX**       |     Acceptable     |     ✅ Excellent     | N/A (for long data) |
| **Data comparison** |      ✅ Easy       |       ❌ Hard        |       ✅ Easy       |
| **Many columns**    |      ✅ Works      |   ⚠️ Gets verbose    |      ✅ Works       |
| **Accessibility**   |  ✅ Native table   |     ⚠️ Confusing     |   ✅ Native table   |
| **Maintenance**     | ✅ No extra markup | ⚠️ `data-label` sync |     ✅ Minimal      |

> [!tip] Which to Choose?
>
> - **Comparison data** (numbers, dates) → Horizontal scroll
> - **Entity listings** (people, products) → Stacked cards on mobile
> - **Long scrollable data** → Fixed header
> - **Best default** → Horizontal scroll (simplest, most accessible)

---

## Interview Talking Points

| Topic                 | Key Point                                                               |
| --------------------- | ----------------------------------------------------------------------- |
| **Semantic HTML**     | `<caption>`, `<thead>`, `<tbody>`, `scope` attributes                   |
| **Horizontal scroll** | Simplest, preserves table structure, good scroll indicators             |
| **Stacked layout**    | `data-label` + `::before` for mobile cards                              |
| **Fixed header**      | `position: sticky` on `<th>` is the modern approach                     |
| **Accessibility**     | `scope="col"` / `scope="row"` for screen reader cell-header association |
| **Performance**       | `<table>` reflow is expensive — avoid frequent DOM changes              |
