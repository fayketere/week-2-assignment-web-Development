# week-2-assignment-web-Development
# Budget Tracker

## Project Description

This is a Week 2 upgrade of the Budget Tracker webpage first built in Week 1.
It's a static HTML/CSS page that lets a user view sample expenses in a table,
see a form for adding new expenses (not yet functional — that comes with
JavaScript in Week 6/7), watch a budgeting tips video, and read usage
instructions in a collapsible section.

## What Was Built This Week

### 1. Expense Table
The old "No expenses yet" placeholder was replaced with a real HTML table
using `<thead>` for the header row (Name, Amount, Category, Date) and
`<tbody>` for 5 rows of hardcoded sample expense data. The table is styled
with `border-collapse: collapse`, cell padding, a colored green header row,
and alternating row shading via `tr:nth-child(even)`.

### 2. Add Expense Form
The category field is now a `<select>` dropdown with 5 options (Food,
Transport, Rent, Entertainment, Other). All inputs are wrapped in a single
`<form>` element and each one has a unique, descriptive `id`
(`expense-name`, `expense-amount`, `expense-category`, `expense-date`) so
they can be targeted by JavaScript later. The submit control is a
`<button type="button">` — it does nothing yet by design.

### 3. Multimedia
A small logo `<img>` sits next to the page heading, with `src`, `alt`, and
`width` all set. A budgeting tips video is embedded further down the page
using an `<iframe>` with `width`, `height`, `title`, and `frameborder`
attributes.

### 4. Interactive Element
A `<details>`/`<summary>` block gives a collapsible "How to use this
tracker" explanation. Table rows get a `:hover` background change, and the
Add Expense button uses `cursor: pointer` on hover.

### 5. Advanced CSS Selectors
Five selector types from the lesson are used in `style.css`:
- **Descendant selector** — `.expenses-section td`
- **Direct child selector** — `.add-expense-section > form`
- **Position pseudo-class** — `tr:nth-child(even)`
- **Negation pseudo-class** — `input:not([type="date"])`
- **Focus state** — `input:focus, select:focus`

## Files

| File | Purpose |
|---|---|
| `index.html` | Page structure: header, expense table, form, video, details section, footer |
| `style.css` | All styling: table borders/colors, form layout, hover/focus states, advanced selectors |
| `README.md` | This file |

## Technologies Used

- HTML5
- CSS3

## Grading Checklist

| Requirement | Included |
|---|---|
| `<table>`, `<thead>`, `<tbody>`, `<tr>`, `<th>`, `<td>` | ✅ |
| 5+ sample expense rows | ✅ |
| `<select>` with 5+ options | ✅ |
| Inputs wrapped in `<form>` | ✅ |
| `<button type="button">` | ✅ |
| Matching `id` on every input | ✅ |
| `<img>` with `src`/`alt`/`width` | ✅ |
| `<iframe>` with `width`/`height`/`title`/`frameborder` | ✅ |
| `<details>` / `<summary>` | ✅ |
| `:hover` on rows and button | ✅ |
| `cursor: pointer` on button | ✅ |
| Descendant selector | ✅ |
| Direct child selector | ✅ |
| `:nth-child()` | ✅ |
| `:not()` | ✅ |
| `:focus` | ✅ |
