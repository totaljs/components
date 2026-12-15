---
name: TreeTable
description: Table whose first column is a tree, with expand and collapse, indentation guides, sorting within siblings, sums rolled up to parents, search that keeps ancestors and children loaded on demand
author: Gera G. Güiles
version: 1
darkmode: true
license: https://www.totaljs.com/license/
created: 2026-12-15 12:43
updated: 2026-12-15 12:43
jcomponent: v20
---

# TreeTable

A table of rows that have rows inside: budgets by area, files in folders, regions with stores and products, accounts and sub-accounts. The first column is the tree (open and close, guides for the levels) and the other columns are values, dates or bars. It renders only the open rows and opening or closing a row changes only its descendants in the page, so it stays fast with 5,000 rows.

The model is an `Array` of rows. A row has an `id` and its values, and it can be nested or flat (both can be mixed):

```js
// Nested: "children" is an Array of rows
[
	{ id: 'mk', name: 'Marketing', children: [
		{ id: 'mk1', name: 'Ads', amount: 42000 },
		{ id: 'mk2', name: 'Events', amount: 18500 }
	] }
]

// Flat: "parentid" is the id of the parent row
[
	{ id: 'mk', name: 'Marketing' },
	{ id: 'mk1', parentid: 'mk', name: 'Ads', amount: 42000 }
]

// Loaded on demand: "children: true" and the "load" callback
{ id: 'assets', name: 'assets', children: true }
```

The columns are an `Array` in another path, named in `columns`. A column has:

- `id {String}` the property of the row
- `name {String}` the header
- `type {String}` `text`, `number`, `date` (a `Date`, an ISO string or a timestamp) or `bar` (a number with a bar relative to the biggest of its siblings)
- `align {String}` `left` or `right`; numbers are on the right by default
- `format {String}` for numbers, words separated by a space: `0` to `9` decimals, `percent` (the value is in percent), `compact` (`12K`), `currency` (the `currency` of the configuration) or a currency code, example: `USD compact`; for dates: `date` (default), `datetime`, `time`, `month` or `year`. Numbers and dates are formatted with `Intl` in the language of the page.
- `sum {Boolean}` `false` keeps the own value of parents in this column when `sums` is on

Notes:

- The first column is the tree. Without columns, the first column is `name`.
- With `sums:true` a parent shows the sum of its children in the `number` and `bar` columns (rolled up through every level); its own value is ignored. A row whose children are not loaded yet keeps its own value.
- Clicking a header sorts the rows **within their siblings** (numbers from the biggest, texts from A, empty values last) and clicking again reverses it. Texts are compared with `Intl.Collator`.
- The search looks in the first column and in the `text` columns. It shows the rows that match and their ancestors (open), and marks the matched text. A row that matches can still be opened to see all its children.
- A row with `children: true` calls `load(row, next)` when it is opened; `next(rows)` adds its children (nested or flat rows, which can again have `children: true`). The answer is kept, so the children stay when the model is set again; an answer for an old model is ignored.
- The opened rows are kept by `id` when the model changes. `expand` opens the first levels of the rows that appear for the first time; a row with `open: true` or `open: false` decides for itself.
- The table is an ARIA `treegrid` with one tab stop: `↓`/`↑` move between rows, `→` opens a row (or goes to its cells), `←` closes it (or goes to the parent), `Home`/`End` first and last row (or cell), `PageUp`/`PageDown` ten rows, `Enter` runs `click` (or opens and closes when there is no `click`) and `Space` opens and closes. Rows have `aria-level`, `aria-expanded`, `aria-posinset` and `aria-setsize`; a row that is loading has `aria-busy`.
- The label of the table is the content of the tag, so it can contain markup and `@(...)` translations; it is the accessible name of the treegrid too. All the texts of the buttons are configuration keys.

__Configuration__:

- `label {String}` the label when the content of the tag is empty (default: `''`)
- `style {String}` `card` (a box) or `minimal` (no box) (default: `card`)
- `columns {String}` the path to the `Array` of columns (default: `''`)
- `search {String}` the placeholder of the search, example: `Search files`; empty hides the search (default: `''`)
- `expandall {String}` the text of the button that opens all the rows, example: `Expand all`; empty hides it (default: `''`)
- `collapseall {String}` the text of the button that closes all the rows, example: `Collapse all`; empty hides it (default: `''`)
- `expand {Number}` the count of levels open at the start, `0` closes everything, `99` opens everything (default: `1`)
- `sums {Boolean}` parents show the sum of their children in the numeric columns (default: `false`)
- `height {Number}` the maximum height in pixels with a scroll and a fixed header, `0` is the full height (default: `0`)
- `sort {String}` the initial sorting, the id of a column and `asc` or `desc`, example: `size desc` (default: `''`)
- `locale {String}` a language for the numbers, the dates and the sorting, example: `es-ES`; empty is the language of the page (default: `''`)
- `currency {String}` the currency of the columns with `format: 'currency'` (default: `EUR`)
- `empty {String}` the text shown when there are no rows, example: `No files` (default: `''`)
- `disabled {Boolean}` the rows cannot be opened, closed or clicked and the search is disabled (default: `false`)

__Callbacks__:

- `click {String}` link to a global `function(row, component)`, executed when the user clicks a row or presses `Enter` on it; `row` is the row of the model
- `load {String}` link to a global `function(row, next)`, executed when the user opens a row with `children: true`; call `next(rows)` with its children

__Methods__:

- `SETTER('treetable/expandall')` opens all the loaded rows
- `SETTER('treetable/collapseall')` closes all the rows
- `SETTER('treetable/expand', id)` opens the row with this `id` and its ancestors and scrolls to it

__Runtime__: jComponent v20, no dependencies.
