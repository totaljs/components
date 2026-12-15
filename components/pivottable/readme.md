---
name: PivotTable
description: Pivot table of a flat list of records with rows, columns, a value and its aggregation, totals, expandable row groups, sorting, heat colours, a setup bar bound to a path and CSV export
author: Gera G. Güiles
version: 1
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-12-15 12:56
updated: 2026-12-15 12:56
jcomponent: v20
---

# PivotTable

Turns a list of records (sales, orders, visits, hours) into a summary table: the values of one or more fields become the rows, the values of other fields become the columns, and every cell is the sum, count, average, minimum or maximum of a numeric field. Rows with several levels (region, then country) are groups that open and close, with their subtotals. The whole pivot is computed in one pass over the records, so 50,000 records take a few tens of milliseconds.

The model is a flat `Array` of records:

```js
[
	{ region: 'South', country: 'Spain', channel: 'Online', date: '2026-03-14', amount: 240, units: 2 },
	{ region: 'North', country: 'Norway', channel: 'Store', date: '2026-04-02', amount: 95, units: 1 }
]
```

The setup of the pivot is an `Object` in another path, named in `setup`. The bar of the component edits it with `SET()`, so the app can store it and set it again:

```js
{
	rows: ['region', 'country'],   // fields of the rows, from the outer level
	columns: ['date'],              // fields of the columns (several make a header with several levels)
	value: 'amount',                // the numeric field of the cells; empty counts the records
	aggregate: 'sum',               // sum, count, avg, min or max
	sort: '-value'                  // label, -label, value or -value (the rows within each group)
}
```

The fields are an optional `Array` in another path, named in `fields`; without it they are guessed from the first records (numbers, dates `yyyy-MM-dd...` and texts) and their names are their ids:

- `id {String}` the property of the record
- `name {String}` the name in the bar and in the headers
- `type {String}` `text`, `number` or `date` (a `Date`, an ISO string or a timestamp)
- `group {String}` for dates: `year`, `quarter`, `month` (default) or `day`; a date without time (`2026-03-14`) is a calendar day and is not moved by the time zone

Notes:

- A cell shows the aggregation of the records of its row and column, a subtotal row of its group, the last column the total of the row and the last row the total of the column (`totals`). The average and the minimum and maximum of a total are computed from the records, not from the cells.
- The rows are sorted within their group by the label (texts with `Intl.Collator`, numbers and dates in their order, empty values last) or by the total; the header of the rows and the header of the totals switch it. The columns are always in the order of their labels.
- `heat` colours the cells with a sequential blue scale that is safe for colour blindness, from light to dark; the value is always written in the cell and the text keeps its contrast. Every level of rows has its own scale, so a subtotal is not compared with a detail.
- The numbers are formatted with `Intl` in the language of the page; `count` always has no decimals.
- Without a `setup` path the setup lives in the component (it starts empty and the bar builds it); `change` still gets it.
- The group rows are buttons with `aria-expanded`, the headers are real `th` with `scope` (and `colgroup` for the merged headers) and the sorted header has `aria-sort`; the first column and the header stay visible when the table scrolls. The bar is made of buttons and native selects with their names.
- The label is the content of the tag, so it can contain markup and `@(...)` translations; it is the caption of the table too. All the texts of the bar are configuration keys.

__Configuration__:

- `label {String}` the label when the content of the tag is empty (default: `''`)
- `style {String}` `card` (a box) or `minimal` (no box) (default: `card`)
- `setup {String}` the path to the setup `Object` (default: `''`)
- `fields {String}` the path to the `Array` of fields (default: `''`)
- `expand {Number}` the count of levels of rows open at the start, `0` closes all the groups (default: `1`)
- `totals {Boolean}` the column and the row of totals (default: `true`)
- `heat {Boolean}` colours the cells by their value (default: `false`)
- `format {String}` the format of the values, words separated by a space: `0` to `9` decimals, `percent` (the value is in percent), `compact` (`12K`), `currency` (the `currency` below) or a currency code; example: `EUR compact` (default: `''`)
- `currency {String}` the currency of the format `currency` (default: `EUR`)
- `locale {String}` a language for the numbers, the dates and the sorting, example: `es-ES`; empty is the language of the page (default: `''`)
- `ui {Boolean}` shows the bar to change the rows, the columns, the value and the aggregation (default: `true`)
- `rowslabel {String}` the name of the rows in the bar (default: `Rows`)
- `columnslabel {String}` the name of the columns in the bar (default: `Columns`)
- `valuelabel {String}` the name of the value in the bar (default: `Value`)
- `aggregatelabel {String}` the name of the aggregation in the bar (default: `Aggregate`)
- `aggregates {String}` the names of `sum`, `count`, `avg`, `min` and `max` separated by commas (default: `Sum,Count,Average,Minimum,Maximum`)
- `add {String}` the first option of the selects that add a field (default: `Add`)
- `remove {String}` the accessible name of the button that removes a field, `{0}` is the field (default: `Remove {0}`)
- `none {String}` the option of the value that counts the records (default: `—`)
- `swap {String}` the accessible name of the button that swaps rows and columns (default: `Swap rows and columns`)
- `csv {String}` the text of a button that downloads the pivot as CSV, example: `CSV`; empty hides it (default: `''`)
- `total {String}` the header of the totals (default: `Total`)
- `blank {String}` the label of an empty value (default: `(empty)`)

__Callbacks__:

- `change {String}` link to a global `function(setup, component)`, executed after the user changes the setup in the bar or the sorting; `setup` is the new setup object

__Methods__:

- `SETTER('pivottable/download', [filename])` downloads the pivot as CSV (default: `pivot.csv`)
- `component.csv()` returns the pivot as CSV text: the deepest rows with all their labels, every column and the totals; the numbers are not formatted

__Runtime__: jComponent v20, no dependencies.
